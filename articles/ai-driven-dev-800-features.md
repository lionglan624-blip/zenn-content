---
title: "AIに800個のFeatureを任せて回した——Claude Code + 自作Dashboardによる個人開発オーケストレーションの全貌"
emoji: "🏗️"
type: "tech"
topics: ["ClaudeCode", "AI駆動開発", "開発自動化", "マルチエージェント", "個人開発"]
published: false
---

## はじめに

Claude Code を使った開発事例は増えてきた。CLAUDE.md のベストプラクティス、Skills/Hooks の活用法、40万行規模のソロ開発——いずれも参考になる先行記事がある。

本記事で共有するのは、それらとは少し異なるレイヤーの話だ。

**「AIに800個以上のFeatureの設計・レビュー・実装・テストを任せ、人間はブラウザから監視・介入するだけ」** という運用を3ヶ月続けてきた結果、何が必要になり、何を作り、どう壊れ、どう直したかの記録。最初のコミットは2025年12月6日。

具体的には以下を公開・解説する:

- **Feature Lifecycle**: 800+ Featureを自動パイプラインで設計・レビュー・実装する仕組み
- **Feature Dashboard**: Claude Code CLIをブラウザから操作するReact + Express製コントロールプレーン
- **CLAUDE.md**: 800行超のプロジェクト指示書——AIを統治する「憲法」
- **19種のカスタムサブエージェント + 14 Skills + 12コマンド**: Opus/Sonnetの使い分け設計
- **段階的開示（Progressive Disclosure）**: コンテキストウィンドウを工学的に管理するSkillシステム
- **破壊禁止ガバナンス**: AIの「善意の破壊」を技術的に不可能にするHook設計
- **運用ツール群**: セッション分析・LSP・診断ツールによるトークン削減と事後分析基盤

先行事例との比較は記事末尾の「先行事例との位置づけ」で整理している。

:::message
本記事はあくまで**開発スタイル・ツール・ワークフロー**の解説です。開発対象のプロダクト自体は非公開です。
:::

---

## 全体アーキテクチャ

### リポジトリ構成

```
project-root/
├── devkit/      ← 開発ツール・PM（本記事の主題）
├── game/        ← ゲームデータ
├── core/        ← C# ランタイムライブラリ (NuGet)
├── engine/      ← ゲームエンジン (Unity)
└── dashboard/   ← Feature Dashboard (React + Express)
```

元々は1リポジトリだったが、以下の理由で5リポに分割した:

- **プロジェクトルートの汚染**: ゲームデータ、エンジン、ツール、PM、ダッシュボードが1箇所に混在し、何がどこにあるか人間にもAIにも不明瞭になった。CLAUDE.mdのパスガイドが肥大化し、AIがファイルを探すだけでトークンを浪費する状態だった
- **関心の分離**: ゲームデータの変更がツールのテストに影響し、ダッシュボードのNode.js依存がC#ビルドと干渉する等、無関係な領域が互いに邪魔をしていた
- **回帰テストの長期化**: `dotnet test` がソリューション全体を対象にするため、ツールの小さな修正でもエンジン全体のテストが走り、フィードバックループが無駄に長くなっていた

分割後は環境変数で相互参照する。devkitがPM・ツール・テスト基盤を一手に担い、dashboardがClaude Code CLIのコントロールプレーンとして独立。coreはNuGetパッケージ（`Era.Core 1.0.0`）として公開し、devkitと他リポはPackageReferenceで参照する。ソース依存ではなくパッケージ依存にすることで、リポ間の結合を疎に保っている。

### 技術スタック

| レイヤー | 技術 |
|----------|------|
| CLIツール (9本) | C# / .NET 10 / C# 14 |
| PM支援ツール | Python (stdlib) |
| セッション復旧 | Node.js |
| スキーマ検証 | Go |
| Dashboard Backend | Express + WebSocket + node-pty |
| Dashboard Frontend | React + Vite |
| プロセス管理 | PM2 (3プロセス) |
| テスト | xUnit v3, Vitest (Dashboard), Stryker (Mutation Testing) |
| ビルド実行 | WSL2 Ubuntu 24.04 |

### なぜWSL2か: Windows Smart App Control制約

本プロジェクトはWindows上で開発しているが、**全ての `dotnet` コマンドはWSL2経由で実行**する。理由はWindows Smart App Controlだ。

Smart App Controlは未署名のプロセス起動をブロックする。`dotnet build` が生成するDLLは当然未署名であり、ビルド成果物の実行が拒否される。Claude CodeのBashツール（Git Bash）から直接 `dotnet test` を実行すると、テストプロセスがSmart App Controlにブロックされ、AIは「テストが落ちた」と誤認して無限デバッグループに入る。

```bash
# 全ての dotnet コマンドは WSL2 経由で実行
MSYS_NO_PATHCONV=1 wsl -- bash -c \
  'cd /mnt/c/project/devkit && dotnet test devkit.sln --blame-hang-timeout 10s'
```

`MSYS_NO_PATHCONV=1` はGit BashのMSYSパス変換を無効化する。これがないと `/mnt/c/...` パスがWindowsパスに変換されてWSL内で壊れる。

この制約はCLAUDE.mdとpre-commit hookの両方で強制し、AIが「直接実行した方が速い」と判断してWSLをバイパスするのを防いでいる。

---

## Feature Lifecycle（機能ライフサイクル）: 1クリックで設計からデプロイまで

### Featureとは何か

本プロジェクトでの「Feature」はGitHub IssueやPRとは異なる。**1つのMarkdownファイル（`feature-{ID}.md`）が、背景・設計思想・AC・タスク・レビュー記録・実行ログを全て含む自己完結した作業単位**だ。

粒度はさまざまで、「ドメインサービスクラスを1つ実装する」ような小さなものから、「テストフレームワークの移行」のような数日がかりのものまである。GitHub Issueのようなチケットではなく、**AIが読み書きする構造化された設計書兼実行記録**として機能する。

Featureの起点は人間のざっくりとした要望だ。「スコア計算を純粋関数にしたい」「CSV閾値を外部化して」程度の一言を伝えると、AIが `feature-{ID}.md` を作成し、Background（問題の背景調査）とPhilosophy（設計思想）を書く。人間はPhilosophyを確認・修正し、あとは `/fc`→`/fl`→`/run` で設計・レビュー・実装まで自動で進む。

800+ Featureの内訳は、コード実装を伴うもの（engine/migration/infra）が約6割、コンテンツ執筆（content）が約3割、調査（research）が約1割。全てが同じLifecycleを通る。

### ワークフロー概要

```
[DRAFT] → /fc → [PROPOSED] → /fl → [REVIEWED] → /run → [WIP] → [DONE]
```

| コマンド | 入力 | 出力 | 実行内容 |
|----------|------|------|----------|
| `/fc` | DRAFTのFeatureファイル | AC, Tasks, 技術設計が追記されたFeature | 3並列調査 → 合意形成 → Derived導出 → AC設計 → 技術設計 → WBS |
| `/fl` | PROPOSEDのFeature | レビュー済みFeature (or BLOCKED) | 参照チェック → レビューループ(最大10周) → AC検証 → 実現可能性 |
| `/run` | REVIEWEDのFeature | 実装済みコード + テスト | TDD RED → GREEN → 検証 → コミット → プッシュ |

CLIではこの3コマンドを順に実行するが、Dashboardのチェーン実行ではFeatureをクリックするだけで3コマンドが自動的に連鎖する。

#### 依存ゲート（Dependency Gate）

Feature間には依存関係がある。`/fl` は前提Featureが `[DONE]` でなければ `[BLOCKED]` を設定し、パイプラインを止める。`/run` 実行時もACに `[B]`（ブロック）マークがあればユーザーに確認する。

800+ Featureを並行で回す以上、**依存違反の早期検出**は必須だ。手動管理では抜けるため、`feature-status.py` で依存ステータスの一括同期を行い、`/fl` のレビューループで機械的に検証する。

Dashboardのチェーン実行では、`/run` 完了後にもう1ステップ走る。**パイプライン自体を改善する**メタコマンド `/imp` だ:

| コマンド | 入力 | 出力 | 実行内容 |
|----------|------|------|----------|
| `/imp` | DONEのFeature | 改善レポート + Skill/Workflow修正 | セッション分析 → パターン検出 → ワークフロー改善提案 |

`/imp` はFeatureを完成させるコマンドではない。完成した後のセッションログを分析し、ワークフロー自体の無駄やモデル使い分けの非効率を検出する。チェーン実行に組み込まれているため、Feature完了のたびに自動で改善提案が蓄積される。詳細は「運用から得た教訓」セクションで後述する。

### Feature Type（種別）別の実行パス

Featureには5つのTypeがあり、**Typeによってサブエージェントとテストランナーが自動的に切り替わる**:

| Type | 主用途 | サブエージェント | テスト実行 |
|------|--------|-----------------|-----------|
| `content` | コンテンツ執筆 | content-writer (opus) | ヘッドレスゲーム実行 |
| `migration` | レガシーコードのC#移植 | implementer (sonnet) | ヘッドレスゲーム実行 |
| `engine` | ゲームエンジン修正 | implementer (sonnet) | xUnit直接 (`dotnet test`) |
| `infra` | ワークフロー・CI・ツール | implementer (sonnet) | xUnit直接 (`dotnet test`) |
| `research` | 調査・分析 | なし（調査のみ） | なし |

`migration` と `engine` は**どちらもC#コードを書く**。差はテストランナーだけだ。`migration` はレガシースクリプトをC#に移植するFeatureで、検証にはゲームエンジンのヘッドレスモードが必要。`engine` はエンジン自体の修正で、xUnitで完結する。

`content` TypeだけはOpusモデルの専用writerを使う。コンテンツ執筆の品質はモデルの言語能力に直結するため、ここだけはコストを惜しまない設計。

### `/fc` の内部: 3並列調査と合意形成（Consensus）

`/fc` は最初に**3つの独立したサブエージェントを並列起動**し、Featureの背景調査を行う。各エージェントは異なる視点（既存コード、関連Feature、ドメイン知識）から調査し、結果を `consensus-synthesizer` が1つのBackground + Root Causeに統合する。

並列調査の意図は速度ではなく**バディ制（見落とし防止・相互チェック）**だ。1つのエージェントに全て任せると、最初に見つけた情報に引きずられる。3つの独立した調査結果を突き合わせることで、見落としを防ぐ。

統合されたBackgroundをもとに、Philosophy導出 → AC設計 → 技術設計 → WBS（タスク分解）が順に走る。

### 設計思想（Philosophy）→ 受入基準（AC）の導出チェーン

このパイプラインの中核は、抽象的な要求から検証可能なAC（Acceptance Criteria: 受入基準）を機械的に生成するプロセスだ。

```markdown
## Philosophy
- **Claim**: ステータス進行度はスコア値に基づいて計算されるべき
- **Derived**: 計算式は純粋関数であり、副作用を持たない
- **Derived**: 閾値変更はCSVで外部化し、再コンパイル不要にする
```

1. 人間がざっくりした要望を伝える（「スコア計算を純粋関数にしたい」等）
2. AIが Background を調査・執筆し、**Claim**（絶対的主張）を含む Philosophy を起草
3. 人間が Claim を確認・修正（ここが唯一の人間の設計判断）
4. `/fc` 実行: `philosophy-deriver` (opus) が **Derived**（導出要件）を生成
5. `ac-designer` (opus) が Derivedから**検証可能なAC**を設計
6. `ac-validator` (opus) が ACの**TDD適合性**を検証

「ステータス進行度はスコア値に基づいて計算されるべき」というClaimから、「`Calculate(500)` が `Level.Medium` を返す」というACが機械的に導出される。人間が関与するのはClaimの確認・修正だけで、Background調査からAC設計まで全てAIが行う。

### Feature ファイルの構造

1つのFeatureファイル（Markdown）が設計書・レビュー記録・実行ログ・AC定義を兼ねる。

```markdown
## Background
[問題の背景]

## Philosophy
- **Claim**: [絶対的主張]
- **Derived**: [導出された要件]

## Acceptance Criteria
| AC# | Description | Type | Method | Matcher | Expected | Status |
|:---:|-------------|------|--------|---------|----------|:------:|
| 1   | ビルド成功   | build | dotnet build | succeeds | — | [ ] |
| 2   | 単体テスト通過 | test | dotnet test | succeeds | — | [ ] |
| 3   | 出力にXを含む | output | --unit | contains | "期待値" | [ ] |

## Tasks
| # | Task | AC | Tag | Status |
|:-:|------|:--:|-----|:------:|
| 1 | Value Object実装 | 1,2 | impl | [ ] |
| 2 | ドメインサービス実装 | 1,2,3 | impl | [ ] |

## Execution Log
<!-- /run の DEVIATION 記録 -->

## Review Notes
<!-- /fl のレビュー修正記録 -->
```

800+のFeatureがこの形式で管理されている。人間がやるのは要望を伝えることとPhilosophy（Claim）の確認・修正だけだ。Background調査、AC設計、タスク分解、技術設計、実装、テスト——全てAIが行う。

---

## Feature Dashboard: ブラウザからAIを操作するUI

Feature DashboardはClaude Code CLIをブラウザUIでラップしたセッション管理ツールだ。Feature一覧のツリーパネルからFeatureをクリックし、チェーン実行を開始する。AskUserQuestionの選択肢やy/n確認はボタンとして表示され、**タップするだけで応答できる**。Remote Desktop越しにスマートフォンから進捗を確認し、必要な入力をタップで返す——という運用が日常になっている。

### なぜ必要になったか

Claude Code CLIは優秀だが、以下の問題がある:

1. **長時間実行**: `/fc`→`/fl`→`/run`のチェーンは1 Feature あたり30分〜2時間
2. **入力待ち**: AskUserQuestion や y/n 確認で人間の応答を待つ
3. **レートリミット**: API 429エラーで中断、手動リトライが必要
4. **セッション管理**: 複数Feature並行時のセッション追跡

### アーキテクチャ

```
Browser (React)
  ↕ WebSocket
Express Backend (:3001)
  ↕ child_process.spawn
Claude CLI (--output-format stream-json)
  ↕
Feature Files (pm/features/*.md)
  ↕ Chokidar FileWatcher
Express Backend (ステータス変更検出 → チェーン実行)
```

PM2で3プロセスを管理:

| プロセス | ポート | 役割 |
|----------|--------|------|
| proxy | 8888 | HTTPプロキシ |
| dashboard-backend | 3001 | Express + WebSocket + CLI制御 |
| dashboard-frontend | 5173 | React (Vite dev server) |

### 主要機能

#### 1. チェーン実行

```
User → "Chain" チェックボックスON → /fc 開始
  → 完了 → FileWatcher が feature-{ID}.md の [PROPOSED] を検出
  → 自動で /fl トリガー
  → 完了 → [REVIEWED] 検出 → 自動で /run
  → 完了 → [DONE] 検出 → 自動で /imp (改善分析)
```

**人間が寝ている間に、AIがFeatureを設計→レビュー→実装→改善分析まで完走する。**

判断が必要な時だけメールで通知が来る。

#### 2. ブラウザ入力ハンドリング

Claude CLIの stdin は `'ignore'` に設定し、**入力をブラウザに強制的にリダイレクト**する。

- **y/n パターン**: CLIが `(y/n)` を出力 → FEにYes/Noボタン表示 → ユーザークリック → `--resume` で再開
- **AskUserQuestion**: tool_use検出 → プロセス即kill → FEに選択肢ボタン表示 → resume
- **フォールバック**: ターミナルで直接操作

```javascript
// streamParser.js (簡略化)
if (content.type === 'tool_use' && content.name === 'AskUserQuestion') {
  this.emit('input-required', { type: 'ask', options: content.input.options });
  this.killForAskUser();  // プロセス停止、FEで入力待ち
}
```

#### 3. 429レートリミット自動リトライ

```
429検出 (2パス: stderr regex + debug log scan)
  → キュー投入
  → 使用率 ≥ 80% なら安全プロファイルに自動切替
  → resetsAt + 1分バッファで自動再実行
  → 最大3回リトライ → 超過でメール通知
```

node-pty によるレートリミット情報キャプチャは、メインプロセスを巻き込まないよう**forked worker**で隔離実行する。ConPTYクラッシュ（Windowsで発生しうる）がバックエンド全体を道連れにしない設計。

#### 4. 実行履歴の永続化

```
_out/tmp/dashboard/execution-history.jsonl
```

PM2再起動（`dr` コマンド）に耐える。JSONL形式で7日ローテーション。セッションIDマッピングも永続化し、中断からの再開を保証する。

### DashboardのUI

```
┌─────────────────────────────────────────────────┐
│ Header: Stats | Rate Limit | Profile | Git状態   │
├──────────┬──────────────────────────────────────┤
│          │  ExecutionPanel                       │
│ TreeView │  ┌─Tab1─┬─Tab2─┬─History─┐           │
│ (Feature │  │ LogViewer (WebSocket stream)  │    │
│  一覧)   │  │ [Phase 3/10] [Context: 45%]  │    │
│          │  │ > Building project...         │    │
│ Phase 24 │  │ > Running tests...            │    │
│ ├ F850 ✅│  │                               │    │
│ ├ F851 ✅│  │ [Yes] [No]  ← 入力ボタン     │    │
│ ├ F852 🔄│  │ [Resume] [Stop] [Terminal]    │    │
│          │  └───────────────────────────────┘    │
├──────────┴──────────────────────────────────────┤
│ QueueIndicator | Chain Progress                  │
└─────────────────────────────────────────────────┘
```

TreeViewはFeatureをPhase別に折りたたみ表示し、ステータスで色分け。ExecutionPanelは複数タブで並行実行を切り替えられる。

---

## CLAUDE.md: 800行のプロジェクト指示書

### 設計思想

CLAUDE.md は「AIへの指示書」ではなく**「プロジェクトの憲法」**として設計している。

先行記事で指摘されている「CLAUDE.mdが長すぎるとルールが埋もれる」問題は、本プロジェクトでも発生した。対策として以下の構造を採用している:

```
CLAUDE.md (800行: 憲法 = 最上位ルール + クイックリファレンス)
  ↓ 参照
.claude/skills/*/SKILL.md (詳細手順 = 法律)
  ↓ 参照
.claude/reference/*.md (判断基準 = 判例)
  ↓ 参照
.claude/agents/*.md (実行者定義 = 職務規程)
```

CLAUDE.md自体は**テーブル形式を多用**し、人間にもAIにも高速にスキャンできる形式にしている。

情報の優先度は明確に定義している: **Skills > CLAUDE.md > Commands > Agents**。矛盾が発生した場合、この順序で解決する。

### 主要セクション

#### 1. 設計原則テーブル

単なるベストプラクティス集ではなく、**過去の事故から導出されたルール**を明示する。

| 原則 | CLAUDE.md記載（英語） | 意味 |
|------|----------------------|------|
| **唯一の情報源（SSOT）** | Skills are the truth | Skillファイルが最上位の正。矛盾時はSkills > CLAUDE.md > commands > agents |
| **テスト駆動（TDD）** | RED->GREEN, test-first | テストを先に書き、失敗を確認してから実装 |
| **曖昧さで停止** | STOP instead of guessing | 不明点は推測せず人間に確認 |
| **関心の分離** | Opus=decisions, Subagent=implementation | Opusは判断のみ。実装はサブエージェントに委譲 |
| **早期失敗** | STOP after 3 failures | 3連続失敗で人間にエスカレーション |
| **テスト不変性** | AC/Regression tests are read-only | テストは書き換え禁止。コードを直す（pre-commit hookで強制） |
| **延期の追跡** | Defer is OK, forget is not | 延期するなら行き先を明記。行き先なき延期は禁止 |
| **前払いゼロ負債** | Pay costs now to eliminate future debt | 「後で直す」は禁止。設計段階でコストを払い切る |

「Zero Debt Upfront」はYAGNIの逆だ。AIに任せる以上、「後で直す」は「永遠に直さない」と同義になる。設計段階でコストを払い切る方針にしている。

「Track What You Skip」にはDeferred Task Protocolが紐づく。AIが「後で対応する」と言う時、**具体的な行き先（Feature ID, Task番号, Phase番号）の記載を必須**とし、「TBD」は禁止している。行き先のない延期は、忘却と同じだからだ。

#### 2. 破壊禁止テーブル

| コマンド | 理由 | 代替手段 |
|---------|------|---------|
| `git checkout -- <file>` | ファイル全体を巻き戻し、部分的な変更が消える | `Edit` ツールで特定行だけ戻す |
| `git reset --hard` | 未コミットの全変更を破壊 | `git stash` |
| `rm` / `rm -rf` | ファイル削除は不可逆 | ユーザーに削除を依頼 |

このルールは過去の実データ損失事故（`git checkout -- TreeView.jsx`で手動変更が消失）から生まれた。CLAUDE.mdに書くだけでなく、PreToolUse Hookで技術的に強制している:

```bash
# ~/.claude/hooks/guard-bash.sh (PreToolUse Hook)
# deny判定はJSONのdecisionフィールドで制御
if echo "$command" | grep -qE 'git (checkout|restore) (--|\.)|git reset --hard|rm -rf'; then
  echo '{"decision":"deny","reason":"Destructive command blocked by policy"}'
fi
```

#### 3. エスカレーションポリシー

| 状況 | 対応 |
|------|------|
| テストフレームワーク自体のバグ | **停止** → ユーザーに報告 |
| ドキュメントと実際の挙動の不一致 | **停止** → ユーザーに報告 |
| 3回連続の失敗 | **停止** → ユーザーに報告 |

AIは「なんとかしよう」とする。テストが通らなければワークアラウンドを試み、ドキュメントと挙動が違えば独自解釈で進む。これを明示的に禁止し、**判断を人間に返す**ポイントを定義している。

#### 4. ツール・パス・コマンドの即引きテーブル

```markdown
## LSP Daemon (C# Semantic Operations)
| Task | Tool | Example |
|------|------|---------|
| File structure | `lsp.py symbols` | `python lsp.py symbols File.cs --depth 1` |
| Symbol search | `lsp.py find` | `python lsp.py find ClassName --path tools/` |
| Method body | `lsp.py find --body` | `python lsp.py find Class/Method --body` |
```

AIがコードベースを探索する際に、Grep/Readの前にLSPを使うよう誘導する。トークン消費を劇的に削減できる（詳細は後述の「運用ツール群」セクション）。

---

## マルチモデル連携: 19種のカスタムエージェント

### Opus = 判断、Sonnet = 実装

Claude Code の `smallModelOverride` でサブエージェントのデフォルトモデルを制御できるが、本プロジェクトではそれを超えて**エージェント種別ごとにモデルを指定**している。

```markdown
<!-- .claude/reference/agent-registry.md (抜粋) -->
| Agent | Model | Role |
|-------|:-----:|------|
| consensus-synthesizer | sonnet | 調査結果の統合 |
| feature-reviewer | opus | Featureの意味的レビュー |
| ac-designer | opus | AC設計 + Philosophy導出 |
| ac-validator | opus | AC TDD検証 |
| tech-designer | sonnet | 技術設計 |
| wbs-generator | sonnet | タスク分解 |
| implementer | sonnet | コード実装 |
| content-writer | opus | コンテンツ執筆 |
| debugger | sonnet→opus | デバッグ (3回失敗でopusにエスカレーション) |
| smart-implementer | opus | 複雑なマルチファイルリファクタリング (implementerのエスカレーション先) |
| drift-checker | sonnet | 並行Feature間のコードベース整合性検出 |
```

**判断（レビュー、AC設計、品質検証）にはOpus、実装（コード生成、技術設計、タスク分解）にはSonnet。** コスト比で約5倍の差があるため、この使い分けだけで月額コストが大幅に変わる。

debuggerとimplementerには**段階的エスカレーション**パターンを導入している。debuggerはSonnetで3回失敗するとOpusに自動昇格。implementerも、複雑なマルチファイルリファクタリングやアーキテクチャ変更ではsmart-implementer（Opus）にエスカレーションする。**デフォルトは安く、必要な時だけ高く**。

### カスタム定義の全体像

本プロジェクトの `.claude/` ディレクトリには3種類のカスタム定義がある:

| 種類 | 数 | 役割 | 例 |
|------|:--:|------|-----|
| **Agents** (`.claude/agents/*.md`) | 19 | 実行者定義（モデル・ツール制限・プロンプト） | implementer, debugger, smart-implementer |
| **Skills** (`.claude/skills/*/SKILL.md`) | 14 | 段階的にロードされるドメイン知識・手順 | run-workflow, fl-workflow, testing |
| **Commands** (`.claude/commands/*.md`) | 12 | ユーザー起動のスラッシュコマンド | /fc, /fl, /run, /imp, /commit |

Agentsは `.claude/agents/{name}.md` のfrontmatterでモデルとツール制限を宣言する。Claude Codeはこのfrontmatterを自動ロードし、例えば `ac-tester` は読み取り専用ツール（Read, Glob, Grep, Bash）だけが許可され、**コードを書き換えるツール（Edit, Write）は物理的に使えない**。

### 振り分けルール（ディスパッチ）

CLAUDE.mdに以下のテーブルを置くことで、Opusオーケストレーターが「自分で実装しない」ことを強制する:

| 判断基準 | 対応 |
|---------|------|
| **判断**を下す？ | OK（Opus直接） |
| コードを**読んで**理解する？ | OK（Opus直接） |
| コードを**書く・編集する**？ | **サブエージェントに委譲** |
| **テスト**を実行する？ | **テスターに委譲** |

これは [Claude Code公式のサブエージェントパターン](https://claudefa.st/blog/guide/agents/sub-agent-best-practices)を踏まえつつ、**オーケストレーター自身がコードを書かない**という制約を追加したもの。オーケストレーターがコードを書き始めると、コンテキストがコード詳細で埋まり、全体の判断力が落ちるため。

---

## 段階的開示（Progressive Disclosure）: コンテキストウィンドウの工学的管理

### 問題

Claude Code のコンテキストウィンドウは有限リソースだ。800行のCLAUDE.md + Feature本文 + コード + テスト結果を全て載せると、複雑なFeatureでは80%を超えてしまう。

さらに深刻なのは、コンテキストが埋まるとAIが**ワークフローの手順を忘れる**ことだ。10フェーズあるワークフローの途中でルールを飛ばし、「なぜ手順を飛ばしたのか」と尋ねると「忘れていました」と答える。全手順を最初からコンテキストに載せておくと、後半のフェーズでは前半のルールが確率的に無視される。

### 解決: Skillの段階的ロード

```
.claude/skills/
├── run-workflow/
│   ├── SKILL.md        ← エントリーポイント（概要のみ）
│   ├── PHASE-1.md      ← 初期化
│   ├── PHASE-2.md      ← 調査
│   ├── PHASE-3.md      ← TDD RED
│   ├── PHASE-4.md      ← TDD GREEN
│   ├── PHASE-6.md      ← 検証
│   ├── ...
│   └── PHASE-10.md     ← コミット・プッシュ
```

`/run` コマンド実行時:

1. `Skill(run-workflow)` → SKILL.md（概要 + Phase一覧）をロード
2. Phase 1 完了 → PHASE-1.md をアンロード、PHASE-2.md をロード
3. Phase 2 完了 → 同様に次をロード
4. **同時に2つ以上のPhase詳細がコンテキストに載ることはない**

```markdown
<!-- SKILL.md のエントリーポイント例 -->
---
name: run-workflow
description: Feature implementation workflow
---
# /run Workflow
## Phases
1. Initialize → Read PHASE-1.md
2. Investigation → Read PHASE-2.md
...
## Start
Read `.claude/skills/run-workflow/PHASE-1.md` to begin.
```

### コンテキスト圧力ゲート（Context Pressure Gate）

Phase 7 と Phase 9 の入口でコンテキスト使用率をチェックし、80%を超えていたら**graceful exit**する:

```markdown
<!-- PHASE-9.md (抜粋) -->
## Context Pressure Gate
If context usage ≥ 80%:
1. Save current progress to Execution Log
2. Record resume point marker
3. Exit with instruction to resume
```

これにより、コンテキスト枯渇によるAIの品質劣化（ルール忘れ、ハルシネーション増加）を防ぐ。

---

## テスト不変性と品質ゲート

### AC (Acceptance Criteria) のmatcher-based検証

```markdown
| AC# | Description | Type | Method | Matcher | Expected | Status |
|:---:|-------------|------|--------|---------|----------|:------:|
| 1 | ビルド成功 | build | dotnet build | succeeds | — | [x] |
| 2 | クラスが存在 | code | grep | contains | "public class Foo" | [x] |
| 3 | テスト通過 | test | dotnet test | succeeds | — | [x] |
| 4 | 出力値が閾値以上 | output | --unit | gte | "100" | [ ] |
```

**Matcher（照合器）** は `equals`（一致）, `contains`（含む）, `matches`（正規表現）, `gte`（以上）, `count_equals`（件数一致）等の14種。「なんとなくOK」という判定を排除し、**機械的に検証可能な形式**でACを定義する。

### pre-commit hookによる品質ゲート

pre-commit hookは単なるリントチェックではなく、**プロジェクトの品質ポリシーを技術的に強制するゲート**として機能する:

| チェック | 内容 |
|----------|------|
| **テスト不変性** | `test/ac/` 配下の変更を検出したらコミット拒否 |
| **ビルドゲート** | WSL経由の `dotnet build` + `dotnet test` が通らなければコミット拒否 |
| **一時ファイルローテーション** | `_out/test-results/`（7日）、`_out/logs/ci/`（30日）、`pm/cache/`（90日）の自動クリーンアップ |
| **コミット規約** | `feat:` / `fix:` / `docs:` / `refactor:` / `test:` プレフィックスの強制 |

テスト不変性は特に重要だ。ACとリグレッションテストは**書き換え保護**されており、AIが「テストを直す」のではなく「コードを直す」ことを強制する。

```bash
# .githooks/pre-commit (抜粋)
# test/ac/ 配下の変更を検出したらコミット拒否
if git diff --cached --name-only | grep -q '^test/ac/'; then
  echo "ERROR: AC files are immutable. Fix the code, not the tests."
  exit 1
fi
```

### TreatWarningsAsErrors: ビルド時の品質強制

`Directory.Build.props` で `TreatWarningsAsErrors=true` を設定し、**全ての警告をビルドエラーに昇格**させている。AIが生成するコードに未使用変数やnullability警告が残っていれば、ビルド自体が通らない。

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
</PropertyGroup>
```

テスト出力ディレクトリ（`_out/`）やアーカイブ済みコードは明示的にオプトアウトし、新規コードだけに品質を強制する。

### 変異テスト（Mutation Testing）: テストの品質をテストする

テストが通ることと、テストが意味のある検証をしていることは別だ。全てのアサーションを `Assert.True(true)` にしてもテストは通る。

本プロジェクトではStryker（.NET用ミューテーションテスト）を導入し、**テスト自体の品質**を検証している:

```bash
# コードに意図的な変異（+を-に変える等）を注入し、テストが検出するか確認
dotnet stryker --project MyParser.Tests
```

ミューテーションスコアが閾値を下回るFeatureは、テストが通っていても品質ゲートで弾かれる。AIが「テストを書いた」と報告しても、そのテストが本当に意味のある検証をしているかを機械的に確認する仕組みだ。

---

## 運用ツール群: トークン削減と事後分析基盤

AIに800+ Featureを任せると、**AIの作業を支援するツール**が必要になる。CLAUDE.mdでの指示だけでは不十分な領域——トークン消費の最適化、障害の事後分析、セッション間の知識永続化——を専用ツールで解決している。

### LSP Daemon: MCP初回ツール説明のコンテキスト回避

[Language Server Protocol (LSP)](https://microsoft.github.io/language-server-protocol/) はIDEの「定義へジャンプ」「参照検索」「リネーム」等をエディタ非依存で提供するプロトコルだ。C#ならRoslyn/OmniSharp、TypeScriptならtsserver、PythonならPylsp等、各言語に対応するLanguage Serverがある。

[Serena](https://github.com/oraios/serena)（MIT License）は、このLSPをMCPサーバーとしてラップし、AIエージェントから「シンボル検索」「参照検索」「リネーム」等のセマンティック操作を使えるようにしたツールだ。30以上の言語に対応し、MCPサーバーとしても、Python APIとしても利用できる。

ただし、MCPにはコンテキスト上の構造的問題がある。MCPサーバーが提供するツール群の**スキーマ説明が初回接続時にコンテキストに載り、セッション中ずっと残り続ける**。Serenaのように多機能なMCPサーバー（8種以上のツールを提供）ほどこのコストは大きい。さらに、各ツール呼び出しの結果もコンテキストに蓄積される。

本プロジェクトではSerenaをMCPサーバーとしては使わず、**Python APIを直接呼び出すHTTP Daemon**として常駐させている。CLIラッパー経由でBashツールから呼び出すため、MCPツールのスキーマがコンテキストに載ることなく、必要な情報だけが返る:

```bash
# ファイルの構造を概観（メソッド一覧だけ取得）
python lsp.py symbols tools/dotnet/MyParser/Parser.cs --depth 1

# クラス検索（全ファイルを読まずにシンボル名で絞り込み）
python lsp.py find ScoreCalculator --path tools/dotnet/

# メソッド本文だけ取得（ファイル全体を読まない）
python lsp.py find ScoreCalculator/Calculate --path ScoreCalculator.cs --body

# 参照検索（どこから呼ばれているか）
python lsp.py refs Calculate --path ScoreCalculator.cs
```

例えば「`Calculate` メソッドの実装を確認したい」場合を比較する:

| 手段 | 操作 | コンテキスト消費 | ノイズ |
|------|------|:---------------:|:------:|
| **Read** | ファイル全体を読む（500行） | ~2,000トークン | クラス全体が載る。目的のメソッドは20行 |
| **Grep** | `Calculate` を検索 | ヒット行 × ファイル数 | 変数名 `calculatedValue`、コメント `// Calculate...`、テストの `Calculate` も全てヒット |
| **LSP find --body** | メソッド本文だけ取得 | ~100トークン | メソッド本文のみ。同名変数・コメント・テストは返らない |

Grepは文字列マッチなので、**同名の変数、コメント内の言及、テストコード内の呼び出し**が全てノイズとして返る。C#のようにnamespace・クラス・メソッドの階層が深い言語では、目的のシンボルにたどり着くまでに複数回のGrep → Read を繰り返すことになる。LSPはシンボルテーブルを使うため、「`ScoreCalculator` クラスの `Calculate` メソッド」をピンポイントで返せる。

CLAUDE.mdの即引きテーブルにこれらのコマンドを載せることで、AIが**Read/Grepの前にLSPを使う習慣**を形成している。

PM2で常駐させているため起動コストはゼロ。Claude Codeのセッション開始時に毎回接続確認し、落ちていれば自動再起動する。

### セッション分析ツール: session-search.py

Dashboardのチェーン実行により、人間が見ていないセッションが大量に生まれる。寝ている間に `/fc`→`/fl`→`/run` が走り、途中で失敗していた場合、**何が起きたかを事後に特定する手段**が必須になる。

Claude Codeは全セッションをJSONL形式で保存する。このJSONLを構造的に検索・分析するツールを自作している:

```bash
# 最近のセッション一覧
python session-search.py --list --after 2026-03-01

# 特定セッションのタイムライン（各ステップの所要時間）
python session-search.py --session 37ef --timeline

# セッションの死因分析（最後のエラー、コンテキスト使用率推移）
python session-search.py --session 37ef --autopsy

# テキスト検索（全セッション横断）
python session-search.py "rate limit" --after 2026-03-01

# サブエージェントのトレース
python session-search.py --session 37ef --trace a396 --verbose

# 特定ツールの使用箇所
python session-search.py --tool AskUserQuestion --session 37ef
```

`/imp` コマンドが「275回無駄に実行されたフェーズ」を検出できるのは、このツールがセッションJSONLを構造的にパースしているからだ。手動でJSONLを `grep` するのは非現実的——1セッションで数万行になる。

### PM支援ツール: ac_ops.py / feature-status.py

800+ Featureを管理するには、Feature横断の一括操作ツールも必要になる:

```bash
# AC操作（ステータス一括更新、検証結果の書き込み）
python ac_ops.py --help

# Feature間の依存ステータス同期
python feature-status.py --sync-deps
```

`ac_ops.py` はACテーブルの機械的操作（ステータスの一括更新、検証結果の書き込み等）を行う。`feature-status.py` はFeature間の依存グラフを走査し、前提Featureのステータス変更を下流に伝播させる。いずれも手動でMarkdownを編集する代わりに、**構造を理解したパーサー経由で操作する**ことで整合性を保つ。

### Dashboard診断ツール: dashboard_diag.py / pm2_diag.py

Dashboardのチェーン実行が途中で止まった時、**何が起きたかを1コマンドで把握する**ための診断ツール:

```bash
# 実行IDから全情報を集約（API状態 + アプリログ + 履歴）
python dashboard_diag.py --exec fec15530-...

# スタック（完了せず放置された）実行の検出
python dashboard_diag.py --check-stale

# PM2のクラッシュ・再起動イベント抽出
python pm2_diag.py --after 2026-03-04 --type crash
```

これらのツールは「AIの失敗をAI自身が分析する」ためのインフラでもある。`/imp` や debugger エージェントがこれらを呼び出し、失敗原因を特定する。

### Auto Memory: セッション間の知識永続化

Claude Codeは各セッションで独立したコンテキストを持つ。セッションAで得た知見はセッションBには引き継がれない——はずだが、Auto Memory（MEMORY.md）で永続化している:

```markdown
# MEMORY.md (抜粋)
## Workflow Optimization Audit (2026-03-06)

### Completed (ACCEPT — applied)
- /run Phase 5 (TDD Refactor) — deleted (275+ features, 0 meaningful refactoring)
- FL Phase 8 (Handoff Validation) — deleted (0 fix, upstream triple-covered)
- consensus-synthesizer: opus → sonnet降格（集約作業、品質差なし）
```

`/imp` で検出されたワークフロー改善がMEMORY.mdに記録され、次セッションのAIはこの記録を読んで「すでに適用済みの改善」と「まだ未適用の改善」を区別できる。

単なるメモ帳ではなく、**セマンティックに整理されたプロジェクト記憶**として運用している。トピック別にファイルを分割し（`debugging.md`, `patterns.md`等）、MEMORY.mdからリンクする構造。200行を超えると切り詰められるため、簡潔さが強制される。

---

## 運用から得た教訓

### 1. AIは「善意で壊す」

`git checkout -- .` でファイルを「きれいに」しようとする。テストが通らなければテストを書き換える。ドキュメントと挙動が違えばドキュメントを「修正」する。

**対策**: 破壊コマンドのHook禁止 + テスト不変性 + エスカレーションポリシー。ルールに書くだけでは不十分で、**技術的に不可能にする**必要がある。

### 2. コンテキストは「消える」のではなく「薄まる」

コンテキストウィンドウの後半では、前半のルールの遵守率が下がる。完全に忘れるのではなく、確率的に無視するようになる。

**対策**: Progressive Disclosure + コンテキスト圧力ゲート。重要なルールは**その時点で必要なPhaseファイルに再記載**する。

### 3. 「後で直す」は「直さない」と同義

AIに「後で対応する」と言わせると、そのタスクは消える。次のセッションでは覚えていない。

**対策**: Deferred Task Protocol。延期するなら必ず**具体的な行き先（Feature ID、Task番号、Phase番号）を記録**する。「TBD」は禁止。行き先の記載がないものは、pre-commitフックでは弾かないが、`/fl` レビューループで検出・修正される。

### 4. 判定は二値、除外には正当化を要求する

AIは「おそらくOK」「高い確率で正しい」といった曖昧な判定を好む。しかし800+ Featureのパイプラインでは、曖昧な判定は**伝播して増幅する**。ACのmatcher-based検証（前述）は、PASS/FAILの二値判定を技術的に強制する仕組みだ。

同様に、AIがACやテストを「今回は対象外」と除外しようとする場合、**除外の正当化と追跡先の明記**を要求する。正当化のない除外は、次の `/fl` レビューループで検出される。

### 5. 症状ではなく根本原因を直す

AIはエラーが出ると表層的なワークアラウンドに走りやすい。型エラーが出れば `as any` でキャストし、テストが落ちればアサーション値を「実際の出力」に合わせる。

CLAUDE.mdの **Root Cause Resolution** 原則はこれを禁止する。「なぜそのエラーが出るのか」を調査し、根本原因を修正する。3回試して根本原因が特定できなければ、エスカレーションポリシーに従い人間に返す。

### 6. `/imp` でワークフロー自体を継続的に改善する

800+ Featureを回す中で、ワークフローの無駄は自然に蓄積する。それを検出・修正するのが `/imp`（improvement analysis）だ。

`/imp` は完了したFeatureのセッションログ（JSONL）を `session-search.py` 経由で分析し、以下を検出する:

- **無駄なフェーズ**: 何百回実行しても有意な出力がないフェーズ
- **モデルの過剰使用**: Sonnetで十分な作業にOpusを使っている箇所
- **繰り返すエラーパターン**: 同じ種類のbash失敗やAgent ERRの頻出
- **コンテキスト圧迫**: 特定フェーズでのコンテキスト使用率の異常な上昇

実際に `/imp` の分析結果から適用した改善の例:

| 検出 | 改善 | 根拠データ |
|------|------|-----------|
| TDD Refactorフェーズ | 削除 | 275+ Featureで0回の有意なリファクタリング |
| FL Handoff Validation | 削除 | 上流で三重にカバー済み、修正0回 |
| consensus-synthesizer | Opus → Sonnet降格 | 判断ではなく集約作業。品質差なし |
| FCの3画面Sonnet検証 | 1画面Opus直接検証に統合 | 3画面の合議より1画面の高品質判断が効率的 |
| debugger | Sonnet→Opus段階的エスカレーション | Sonnetで解決するケースが大半。3回失敗時のみOpus |

**要点: パイプラインの改善をパイプライン自身に組み込む。** `/imp` がなければ、「275回無駄に実行されたフェーズ」は人間が気づくまで永遠に残り続ける。AIが自分のワークフローの無駄をAI自身が検出・提案し、人間が判断して適用する——これがフィードバックループを閉じるということだ。

Dashboard のチェーン実行では、`/run` 完了後に自動で `/imp` が走る。人間が介入しなくても、Feature完了のたびにワークフロー改善提案が蓄積される。改善結果はAuto Memory（MEMORY.md）に記録され、次セッション以降のAIが参照する。

---

## まとめ

| 要素 | 一般的な運用 | 本プロジェクト |
|------|-------------|---------------|
| CLAUDE.md | ルール集 | プロジェクト憲法 + SSOT階層設計 |
| Feature管理 | 手動 or Issue Tracker | AI駆動の完全自動Lifecycle + Type別パイプライン |
| Dashboard | 監視用 | 実行制御 + チェーン + 入力ハンドリング |
| サブエージェント | 1-2種 | 19種カスタムエージェント + 14 Skills + 12コマンド |
| コンテキスト管理 | 意識しない | 段階的開示 + 圧力ゲート |
| コード探索 | Read/Grep全文読み | LSP Daemonでシンボル単位の絞り込み |
| AI安全性 | 信頼ベース | Hook + pre-commit + ポリシーで技術的強制 |
| テスト品質 | テスト通過 = OK | 変異テスト + テスト不変性 |
| 障害分析 | 手動ログ確認 | session-search.py + dashboard_diag.py |
| 知識永続化 | セッション単位で消滅 | 自動記憶（MEMORY.md） |
| ワークフロー改善 | 人間が気づいて直す | `/imp`でAI自身がパイプラインを分析・改善提案 |

この運用が「正解」かはわからない。ただ、800+ Featureを実際に回し続けた結果として、**AIを「信頼するが検証する」ための工学的基盤**が必要だという結論には至った。

Claude Code のHooks、Skills、SubAgentは、こうした基盤を構築するための十分なプリミティブを提供している。あとは、それをどう組み合わせるか——その一つの解として、本記事が参考になれば幸いだ。

---

## 先行事例との位置づけ

本記事の取り組みがどの文脈に位置するかを整理する。

### 既存の先行事例

#### ワークフロー・オーケストレーション

| 事例 | 概要 | 本記事との差分 |
|------|------|---------------|
| [Codified Context (arXiv 2602.20478)](https://arxiv.org/abs/2602.20478) | 108K行C#・19エージェント・283セッションの開発基盤論文 | 構造が最も近い。ただしDashboard実行制御やFeature Lifecycle自動化は範囲外 |
| [Kiro (AWS)](https://kiro.dev/) | spec-driven workflow。要件→設計→タスク→実装の3フェーズ | AC自動生成あり。ゲート強制やPhilosophy導出はなし |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec/) | Markdown frontmatterでの状態機械（draft→approved→complete） | 状態遷移あり。単一ファイル設計書やmatcher-based ACは範囲外 |
| [40万行ソロ開発 (Zenn)](https://zenn.dev/shusuke_o/articles/f63e1bf61363b8) | Claude Code + 1人でフルスタック＋インフラ開発 | 規模は近いが、Feature Lifecycle自動化やDashboardは未導入 |

#### Dashboard・実行制御

| 事例 | 概要 | 本記事との差分 |
|------|------|---------------|
| [Qlaude](https://github.com/starsh2001/qlaude) | PTYラッパー。キュー型自動進行+状態分類+クラッシュ回復 | キュー型であり、ファイル状態変更による自動トリガーではない |
| [ccremote](https://github.com/generativereality/ccremote) | Discord経由の承認ルーティング+429 quota-aware自動リトライ | 429対応は先行。ブラウザUIやチェーン実行はなし |
| [Claude Code's Missing Dashboard (Medium)](https://ridjex.medium.com/claude-codes-missing-dashboard-so-i-built-one-999f41b97741) | statusLineの拡張ダッシュボード | コスト・トークン監視が主。実行制御なし |
| [AI Coding Agent Dashboard (Marc Nuri)](https://blog.marcnuri.com/ai-coding-agent-dashboard) | 複数デバイスのClaude Codeセッション監視 | セッション監視が主。Feature Lifecycle統合なし |

#### CLAUDE.md・安全性・コンテキスト管理

| 事例 | 概要 | 本記事との差分 |
|------|------|---------------|
| [DCG (Destructive Command Guard)](https://github.com/Dicklesworthstone/misc_coding_agent_tips_and_scripts/blob/main/DESTRUCTIVE_GIT_COMMAND_CLAUDE_HOOKS_SETUP.md) | 破壊コマンドガード | 汎用ガード。代替手段テーブルやテスト不変性は範囲外 |
| [Claude Code Sub-Agent Best Practices](https://claudefa.st/blog/guide/agents/sub-agent-best-practices) | サブエージェントのパラレル/シーケンシャルパターン | パターン解説。19種のエージェント運用実績は未踏 |
| [CLAUDE.md ベストプラクティス (Zenn)](https://zenn.dev/imohuke/articles/claude-code-best-practices-2026) | CLAUDE.md設計の7原則 | 原則レベル。800行の実運用CLAUDE.mdの中身は未公開 |
| [Skills でワークフロー自動化 (Zenn)](https://zenn.dev/mk18/articles/01kj1f4p00-claude-code-skills-workflow) | Skillシステムの基本活用 | 基本パターン。Phase-file分割によるコンテキスト制御は範囲外 |
| [Effective context engineering (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | コンテキストエンジニアリングの公式ガイド | 概念レベル。コンテキスト圧力ゲート（compactではなくabort）は範囲外 |

### 本記事の位置づけ

上記の先行事例が個々のテクニック（spec-driven workflow、Dashboard監視、Hookガード、コンテキスト管理）を解説しているのに対し、本記事はそれらを**統合運用した結果**の事例報告。

個別の要素では先行事例が存在するが、**Feature Lifecycleの自動パイプライン + Dashboardによる実行制御 + Progressive Disclosureによるコンテキスト管理 + `/imp` によるワークフロー自己改善**を組み合わせ、個人開発で3ヶ月・800+ Feature規模で運用した公開記録は、筆者が調べた限り他に見当たらない。

---

## 付録: 自分のDashboardを作るための仕様

本記事のDashboardはプロジェクト固有のワークフローに密結合しており、汎用ツールとして公開する予定はない。代わりに、以下の仕様をClaude Codeに渡せば、自分のプロジェクトに合ったDashboardを作れるはずだ。

### 最小構成

```
Express Backend (:3001)
  ├── Claude CLI spawner (child_process.spawn)
  ├── WebSocket server (リアルタイムログ配信)
  ├── Chokidar FileWatcher (Feature状態変更検出)
  └── 実行履歴 (JSONL永続化)

React Frontend (:5173)
  ├── Feature TreeView (左パネル)
  ├── Execution LogViewer (右パネル、タブ切替)
  └── Input Handler (Yes/No/選択肢ボタン)
```

### Claude CLI連携の要点

```javascript
// 1. CLIはstream-jsonモードで起動し、stdinは閉じる
const proc = spawn('claude', [
  '--output-format', 'stream-json',
  '--resume', sessionId,  // 既存セッション継続時
  '--max-turns', '200',
  '-p', prompt
], { stdio: ['ignore', 'pipe', 'pipe'] });

// 2. stdoutのJSONストリームをパースし、イベントを分類
//    - type: "assistant" → ログ表示
//    - type: "tool_use", name: "AskUserQuestion" → 入力要求
//    - type: "result" → 完了

// 3. 入力が必要な場合はプロセスをkillし、
//    ユーザーの応答を得てから --resume で再開
```

### 入力ハンドリング（3パターン）

| パターン | 検出方法 | 対応 |
|----------|----------|------|
| **y/n確認** | stdout に `(y/n)` を検出 | Yes/Noボタン表示 → `--resume` で `yes` or `no` を渡す |
| **AskUserQuestion** | stream-json の `tool_use` イベント | プロセスkill → 選択肢ボタン表示 → `--resume` で回答を渡す |
| **テキスト入力** | 上記以外の入力待ち | テキストフィールド → `--resume` |

### チェーン実行

```
FileWatcher が feature-{ID}.md を監視
  → ステータス変更検出 ([DRAFT]→[PROPOSED] 等)
  → 次コマンドの自動起動条件を評価
  → 条件合致 → 新しいCLIプロセスをspawn
```

チェーン定義は設定可能にする（例: `/fc` → `/fl` → `/run` → `/imp`）。各ステップ間でFeatureファイルのステータスを確認し、期待するステータスでなければチェーンを中断してメール通知。

### 429レートリミット対応

```
stderr + ログから429を検出
  → resetsAt (リセット時刻) を抽出
  → resetsAt + バッファ(1分) で自動リトライをスケジュール
  → 最大3回 → 超過で通知
```

### あると便利な機能

- **PM2管理**: プロセスのstart/stop/restartをUIから
- **実行履歴**: JSONL形式で永続化、7日ローテーション、フィルタ・検索
- **セッションIDマッピング**: Feature ID ↔ Claude セッションID の対応表を永続化（PM2再起動に耐える）
- **コンテキスト使用率表示**: stream-jsonの `usage` フィールドからリアルタイム計算
- **メール通知**: 入力待ちタイムアウト、チェーン完了、エラー時

:::message
上記の仕様をCLAUDE.mdの「プロジェクト概要」と一緒にClaude Codeに渡せば、基本的なDashboardは1セッションで生成できる。自分のワークフローに合わせてチェーン定義や入力パターンをカスタマイズすること。
:::

### session-search.py: セッションJSONL分析ツール

Claude Codeのセッションログ（`~/.claude/projects/` 配下のJSONL）を構造的に検索・分析するCLIツール。

**解決する問題**: セッションJSONLは1セッションで数万行になる。手動で `grep` するのは非現実的で、サブエージェントのネストやtool_useの構造を理解したパーサーが必要。

**コマンド体系**:

```bash
# セッション一覧（日付フィルタ付き）
session-search --list --after 2026-03-01

# セッション概要（開始時刻、所要時間、ツール使用統計）
session-search --session <prefix> --summary

# タイムライン（各ステップの所要時間、ボトルネック特定）
session-search --session <prefix> --timeline

# 死因分析（最後のエラー、コンテキスト使用率推移、中断理由）
session-search --session <prefix> --autopsy

# テキスト/正規表現検索（全セッション横断）
session-search "pattern" --after 2026-03-01
session-search -r "feature-8[01]\d" --count

# 特定ツールの使用箇所
session-search --tool AskUserQuestion --session <prefix>

# サブエージェントのトレース（ネストした実行の追跡）
session-search --session <prefix> --trace <agent-prefix> --verbose
```

**実装のポイント**:

| 要素 | 仕様 |
|------|------|
| **JSONL構造** | Claude Codeが書き出す各行は `type` フィールドを持つ（`user`, `assistant`, `tool_use`, `tool_result` 等） |
| **セッション特定** | JSONLファイル名の先頭数文字（prefix）で一意に特定。完全IDは不要 |
| **サブエージェント** | `tool_use` の `name: "Agent"` を検出し、その `result` 内にネストしたJSONLがある。再帰的にパース |
| **タイムライン** | 各エントリのタイムスタンプ差分から所要時間を計算。ツール実行時間のTop N表示 |
| **autopsy** | 最後の `tool_result` でエラーを含むもの、コンテキスト使用率の推移（`usage` フィールド）、最後のユーザーメッセージを抽出 |
| **出力幅制御** | `--width N` でターミナル幅に合わせた切り詰め、`--no-truncate` で全文表示 |

### LSP Daemon: MCPをCLIでラップする

LSP系MCPサーバー（[Serena](https://github.com/oraios/serena) 等）のPython APIをHTTP Daemonとして常駐させ、BashツールからCLIコマンドとして呼び出す。SerenaはMITライセンスで、MCPサーバーとしてだけでなくPython APIとしての直接利用も[公式ドキュメントで案内されている](https://oraios.github.io/serena/03-special-guides/custom_agent.html)。

**解決する問題**: MCPサーバーの初回接続時にツール定義がコンテキストに載り、セッション中ずっと残る。多機能なMCPサーバーほどこのコストが大きい。

**コマンド体系**:

```bash
# ファイル内のシンボル一覧（クラス/メソッド構造を概観）
lsp symbols path/to/File.cs --depth 1

# シンボル名でプロジェクト横断検索
lsp find ClassName --path src/

# メソッド本文だけ取得（ファイル全体を読まない）
lsp find ClassName/MethodName --path File.cs --body

# 参照検索（どこから呼ばれているか）
lsp refs MethodName --path File.cs

# リネーム（プロジェクト横断）
lsp rename OldName NewName --path File.cs
```

**アーキテクチャ**:

```
Claude Code (Bash tool)
  → HTTP request (localhost:PORT)
  → LSP Daemon (常駐Python プロセス)
  → Serena Python API (LSPクライアント)
  → Language Server (omnisharp等)
```

**実装のポイント**:

| 要素 | 仕様 |
|------|------|
| **常駐** | PM2等で管理。起動コストゼロ |
| **CLI wrapper** | HTTP APIを叩くPythonスクリプト。引数パースしてGET/POSTするだけ |
| **`--depth`** | symbols の出力階層制御。depth=1 ならクラス名とメソッド名だけ。depth=2 でパラメータまで |
| **`--body`** | find の結果にメソッド本文を含める。これがないとシグネチャだけ返す |
| **パス解決** | CLIに渡すパスはプロジェクトルートからの相対パス。Daemonが絶対パスに変換 |
| **エラー時** | Language Serverが落ちていたら自動再起動を試み、失敗したらエラーメッセージを返す（AIがRead/Grepにフォールバックできるように） |

**CLAUDE.mdへの記載**: 即引きテーブルとしてコマンド例を載せることで、AIが Read/Grep の前に LSP を使う習慣を形成する。

:::message
session-search.py は Python stdlib のみで実装可能。LSP Daemon は使用する Language Server に依存するが、基本的な symbols/find/refs は大半のLSPサーバーが提供している。いずれも「この仕様を渡してClaude Codeに作らせる」ことを想定している。
:::

---

## 参考リンク

### 先行事例 — ワークフロー・オーケストレーション
- [Codified Context: Infrastructure for AI Agents in a Complex Codebase (arXiv)](https://arxiv.org/abs/2602.20478)
- [Kiro — Spec-driven Development by AWS](https://kiro.dev/)
- [OpenSpec — State Machine for AI-driven Features (GitHub)](https://github.com/Fission-AI/OpenSpec/)
- [Claude Code と 1 人で 40 万行規模のフルスタック＋インフラ開発 (Zenn)](https://zenn.dev/shusuke_o/articles/f63e1bf61363b8)

### 先行事例 — Dashboard・実行制御
- [Qlaude — PTY Wrapper with Queue-based Auto-progression (GitHub)](https://github.com/starsh2001/qlaude)
- [ccremote — Discord Approval Routing + Quota-aware Retry (GitHub)](https://github.com/generativereality/ccremote)
- [Claude Code's Missing Dashboard — So I Built One (Medium)](https://ridjex.medium.com/claude-codes-missing-dashboard-so-i-built-one-999f41b97741)
- [AI Coding Agent Dashboard: Orchestrating Claude Code Across Devices (Marc Nuri)](https://blog.marcnuri.com/ai-coding-agent-dashboard)

### 先行事例 — CLAUDE.md・安全性・コンテキスト管理
- [CLAUDE.md運用のベストプラクティス (Zenn)](https://zenn.dev/imohuke/articles/claude-code-best-practices-2026)
- [Claude Code のスキルシステムで開発ワークフローを自動化した話 (Zenn)](https://zenn.dev/mk18/articles/01kj1f4p00-claude-code-skills-workflow)
- [Claude Code Sub-Agents: Parallel vs Sequential Patterns](https://claudefa.st/blog/guide/agents/sub-agent-best-practices)
- [Destructive Command Guard (GitHub)](https://github.com/Dicklesworthstone/misc_coding_agent_tips_and_scripts/blob/main/DESTRUCTIVE_GIT_COMMAND_CLAUDE_HOOKS_SETUP.md)
- [Effective context engineering for AI agents (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Lost in the Middle: How Language Models Use Long Contexts (Stanford)](https://aclanthology.org/2024.tacl-1.9/)

### 業界動向
- [Unlocking exponential value with AI agent orchestration (Deloitte)](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2026/ai-agent-orchestration.html)
- [Spec-driven development: Using markdown as a programming language (GitHub Blog)](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-using-markdown-as-a-programming-language-when-building-with-ai/)

### 公式ドキュメント
- [Claude Code Hooks Reference](https://code.claude.com/docs/en/hooks)
- [Claude Code Model Configuration](https://code.claude.com/docs/en/model-config)
- [Equipping agents for the real world with Agent Skills (Anthropic)](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Serena — LSP-based Coding Agent Toolkit (GitHub)](https://github.com/oraios/serena)
