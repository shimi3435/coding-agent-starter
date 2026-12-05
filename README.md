# coding-agent-starter

CodexとClaude Codeで使う作業ルールを、新しいプロジェクトへコピーして使うスターターです。共通ルールは言語やフレームワークを指定せず、外部SkillやMCPがなくても使えます。必要なツールは利用者が手動で導入します。

配布対象は次の4ファイルです。

```text
coding-agent-starter/
├── README.md
├── AGENTS.md
├── CLAUDE.md
└── rules/
    └── python/
        └── AGENTS.md
```

- [AGENTS.md](AGENTS.md)：要件確認、変更、検証、レビュー、完了報告の共通ルール。
- [CLAUDE.md](CLAUDE.md)：Claude Codeから共通ルールを読むための参照。
- [Pythonの追加ルール](rules/python/AGENTS.md)：Python環境の混在防止と、依存関係・検証の扱い。
- README.md：コピー方法、任意ツールの導入方法、受入確認の手順。

## 共通ルールの導入

利用するCodexまたはClaude Codeを導入済みであることが前提です。ここからのコマンドはUbuntu／WSLのBashで実行します。ルール自体はOSに依存しません。

スターターの取得済みフォルダと導入先を、実際の絶対パスに置き換えてください。以降のコピー手順は同じターミナルで実行します。

```bash
starter_dir="/absolute/path/to/coding-agent-starter"
project_dir="/absolute/path/to/project"
mkdir -p "$project_dir"
cp -n "$starter_dir/AGENTS.md" "$project_dir/AGENTS.md"
```

Claude Codeも使う場合は、次のファイルもコピーします。

```bash
cp -n "$starter_dir/CLAUDE.md" "$project_dir/CLAUDE.md"
```

`cp -n`は既存ファイルを上書きしません。導入先にAGENTS.mdやCLAUDE.mdがある場合は、内容を比較して必要なルールを手動で統合してください。既存の指示を残したまま、共通ルールへの参照を確認します。READMEや任意のルールファイルを丸ごとコピーする必要はありません。

配布時のCLAUDE.mdは次の1行です。

```markdown
@AGENTS.md
```

導入先のルートでエージェントを起動し、読み込んだ作業指示のファイル名と、検証・完了報告のルールを確認してください。その後は変更したい内容を依頼して作業を始められます。構成や実行方法などを、専用の書式へ書き直す必要はありません。

読込の仕様は[CodexのAGENTS.mdガイド](https://developers.openai.com/codex/guides/agents-md)と[Claude Codeのメモリ管理](https://code.claude.com/docs/en/memory)を参照してください。

## Pythonルールの追加

Pythonを扱うプロジェクトだけ、追加ルールをコピーします。

```bash
mkdir -p "$project_dir/rules/python"
cp -n "$starter_dir/rules/python/AGENTS.md" "$project_dir/rules/python/AGENTS.md"
```

導入先のルートAGENTS.mdに次の参照と読込条件を追加してください。ファイルを別階層へ置くだけでは両エージェントでの読込を前提にできません。

```markdown
Pythonのコード・依存関係・実行環境を扱う作業では、`rules/python/AGENTS.md`を読む。
```

新しいセッションでPythonに関する作業を依頼し、追加ファイルを読んだことを確認します。Pythonのバージョンや環境管理ツールは、導入先プロジェクトの指定に従います。

## 任意の開発ツール

以下は必要なものだけ導入してください。導入済みの場合は、プロジェクトが指定するバージョンや既存の設定を優先します。コマンドを実行する前に公式手順を確認し、インストーラーがPATHの変更を案内した場合は、その案内に従ってターミナルを開き直してください。他のOSの手順も各公式リンクから確認できます。

`curl`を使う手順で、まだ`curl`が導入されていない場合は先に導入します。

```bash
sudo apt update
sudo apt install -y curl
```

### uv

Pythonの環境・依存関係・単独のツールを管理します。uvを採用するプロジェクトや、後述のSerenaを導入する場合の候補です。Pythonルールの利用にuvは必須ではありません。

[公式インストール手順](https://docs.astral.sh/uv/getting-started/installation/)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

PATHの設定後、導入を確認します。

```bash
uv --version
```

### Node.js

JavaScriptの開発や、Node.jsで動作するツールを使う場合に導入します。未導入の場合は、公式サイトが案内するnvmでLTS版を選べます。既存プロジェクトに指定があれば、そのバージョンを使ってください。

[公式ダウンロード案内](https://nodejs.org/en/download)・[nvmの公式手順](https://github.com/nvm-sh/nvm#installing-and-updating)

配置先は既存の`NVM_DIR`を優先し、値がなければ`$XDG_CONFIG_HOME/nvm`、`XDG_CONFIG_HOME`にも値がなければ`$HOME/.nvm`を使います。

```bash
export NVM_DIR="${NVM_DIR:-$([ -z "${XDG_CONFIG_HOME:-}" ] && printf %s "$HOME/.nvm" || printf %s "$XDG_CONFIG_HOME/nvm")}"
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
. "$NVM_DIR/nvm.sh"
nvm install --lts
node --version
npm --version
```

### GitHub CLI

ターミナルからIssueやPRを操作する場合に使います。以下はUbuntu向けの公式パッケージリポジトリを追加する手順です。

[公式Linux導入手順](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

```bash
sudo apt update &&
sudo apt install -y wget &&
sudo mkdir -p -m 755 /etc/apt/keyrings &&
gh_keyring_file="$(mktemp)" &&
wget -nv -O "$gh_keyring_file" https://cli.github.com/packages/githubcli-archive-keyring.gpg &&
sudo install -m 644 "$gh_keyring_file" /etc/apt/keyrings/githubcli-archive-keyring.gpg &&
sudo mkdir -p -m 755 /etc/apt/sources.list.d &&
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list &&
sudo apt update &&
sudo apt install -y gh &&
gh --version
```

導入後、使用するアカウントで認証します。

```bash
gh auth login
gh auth status
```

### OpenSpec

仕様や変更計画をファイルで管理したい場合に使います。共通ルールではOpenSpecや特定の仕様書形式を必須にしていません。

[公式インストール手順](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/installation.md)・[プロジェクト設定](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/setup.md)

公式のstandaloneインストーラーを使う方法では、Node.jsの導入は不要です。

```bash
curl -fsSL https://openspec.dev/cli/install.sh | sh
```

PATHの設定後、導入を確認します。

```bash
openspec --version
```

次のパスを導入先プロジェクトの絶対パスに置き換えて、初期設定を実行します。

```bash
project_dir="/absolute/path/to/project"
cd "${project_dir:?導入先の絶対パスを指定してください}" && openspec init
```

公式手順でSkillの配置範囲を確認し、利用するエージェントを選択してください。初期設定により`openspec/`やSkillの設定が追加されます。生成された内容を確認し、以後の更新もOpenSpecの公式手順に従います。

## 任意のMCP

MCPはエージェントから外部の検索・編集などの機能を利用するための接続方式です。ここでは用途の異なる2つを紹介します。設定ファイルや認証情報はスターターに同梱しません。

### Context7

ライブラリの現在のドキュメントやAPIの使い方を調べる場合に使います。公式プラグインはホスト型MCPへ接続するため、ローカルのNode.jsは不要です。

[Codex向け公式手順](https://github.com/upstash/context7/blob/master/docs/clients/codex.mdx)・[Claude Code向け公式手順](https://github.com/upstash/context7/blob/master/docs/clients/claude-code.mdx)

Codexではターミナルで実行します。

```bash
codex plugin marketplace add upstash/context7
codex plugin add context7@context7-marketplace
```

案内に従ってOAuthでログインし、新しいスレッドを開始してください。

Claude Codeでは起動後の入力欄で実行します。

```text
/plugin marketplace add upstash/context7
/plugin install context7@context7-marketplace
```

Claude Codeを再起動し、`/mcp`でContext7を選択してログインします。導入後はライブラリ名と調べたい機能を指定してContext7での調査を依頼し、MCPの呼び出し結果を確認してください。

### Serena

コードベースが成長し、シンボル単位の検索や編集が必要になった場合の追加候補です。言語に応じた実行環境や言語サーバーなどの前提を、公式ドキュメントで確認してください。

[公式リポジトリ](https://github.com/oraios/serena)・[クライアント設定](https://github.com/oraios/serena/blob/main/docs/02-usage/030_clients.md)

uvで、プロジェクトとは別のツール用環境へ導入します。ここで指定するPython 3.13はSerena用であり、プロジェクトのPythonバージョンを指定するものではありません。

```bash
uv tool install -p 3.13 serena-agent
serena --help
```

使用するクライアントの設定コマンドを実行します。

```bash
serena setup codex
```

```bash
serena setup claude-code
```

クライアントを再起動してMCPの接続状態を確認し、エージェントに対象プロジェクトの有効化とSerenaの初期説明の読込を依頼してください。プロジェクト設定やメモリが生成される場合は、内容を確認します。

## Matt PocockのSkills

Skillは要件整理、調査、実装などの詳しい進め方をエージェントへ渡すものです。ここでは公式プラグインに含まれる全27種を紹介します。導入は任意で、すべての作業で全Skillを使う必要はありません。

### 導入と更新

[公式README](https://github.com/mattpocock/skills#installation-30-second-setup)に従い、使用するクライアントへ導入します。

Claude Codeではターミナルで実行します。

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

Codexではターミナルで実行します。

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Claude Codeでは`/plugin`、Codexでは`codex plugin list`で導入状態を確認してください。公式READMEでは、Claude Codeの公式マーケットプレイス経由の導入は既定で自動更新され、Codexでは起動時に更新されると案内されています。同じクライアントに手動コピー版も導入すると重複するため、導入方式を一つにそろえます。

### プロジェクトの設定

プラグイン導入後、対象プロジェクトのルートでエージェントを起動します。公式セットアップは各クライアントの入力欄から呼び出してください。

Codexでは次のように入力します。

```text
$mattpocock-skills:setup-matt-pocock-skills このプロジェクトを設定してください。
```

Claude Codeでは次のように入力します。

```text
/mattpocock-skills:setup-matt-pocock-skills このプロジェクトを設定してください。
```

Issue tracker、triage用のラベル、用語集・ADRの配置などを対話で設定します。公式セットアップは`docs/agents/`などへ設定ファイルを追加し、CLAUDE.mdがあればそこへ指示を追記します。選んだ設定によっては、GitHub／GitLabのラベルも作成します。

導入後は公式セットアップの出力を優先します。CLAUDE.mdへの追記を許容し、スターター側でAGENTS.mdへの移動や自動同期は行いません。外部Skillのセットアップ後も追加設定が両エージェントへ同じように伝わることは、スターターの受入条件に含めません。

一部のSkillはIssue trackerの設定、サブエージェント、テスト対象の事前合意などを必要とします。使うSkillの公式説明を確認してください。導入・更新・設定は公式の仕組みに任せ、共通AGENTS.mdにはSkill名や呼び出し対応表を追加しません。

### Skill一覧

2026年12月4日に[公式プラグイン定義](https://github.com/mattpocock/skills/blob/main/.claude-plugin/plugin.json)の27種を確認しました。プラグインに含まれない`in-progress`と`misc`のSkillは掲載対象外です。最新の収録内容と呼び出し方法は、各公式リンクを参照してください。

Engineeringの20種です。

- [ask-matt](https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md)：状況に合うSkillや進め方を案内します。
- [diagnosing-bugs](https://github.com/mattpocock/skills/blob/main/skills/engineering/diagnosing-bugs/SKILL.md)：不具合や性能問題を再現し、原因を調べます。
- [grill-with-docs](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md)：要件を整理し、用語や設計判断を記録します。
- [triage](https://github.com/mattpocock/skills/blob/main/skills/engineering/triage/SKILL.md)：Issueを分類し、状態を整理します。
- [improve-codebase-architecture](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md)：コードの構造を調べ、改善候補を提示します。
- [setup-matt-pocock-skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)：プロジェクト向けの初期設定を行います。
- [tdd](https://github.com/mattpocock/skills/blob/main/skills/engineering/tdd/SKILL.md)：テストを設計し、テスト先行で実装します。
- [to-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-spec/SKILL.md)：会話の内容を仕様にまとめ、Issue trackerへ登録します。
- [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md)：計画をタスクへ分割し、依存関係を整理します。
- [wayfinder](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md)：大きな計画を進めるための判断事項を整理します。
- [implement](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement/SKILL.md)：仕様やタスクに沿って実装を進めます。
- [implement-spec](https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md)：仕様全体の実装を複数のエージェントで進めます。
- [prototype](https://github.com/mattpocock/skills/blob/main/skills/engineering/prototype/SKILL.md)：設計判断のための試作品を作ります。
- [research](https://github.com/mattpocock/skills/blob/main/skills/engineering/research/SKILL.md)：資料を調査し、出典付きの記録を作ります。
- [domain-modeling](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md)：用語とドメインモデルを整理します。
- [codebase-design](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md)：モジュールの境界やインターフェースを設計します。
- [code-review](https://github.com/mattpocock/skills/blob/main/skills/engineering/code-review/SKILL.md)：規約と仕様の両面から変更をレビューします。
- [pr](https://github.com/mattpocock/skills/blob/main/skills/engineering/pr/SKILL.md)：PRの本文を作ります。
- [retro](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md)：作業後に開発環境の改善を提案します。
- [wizard](https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/SKILL.md)：人が実施する作業を案内する対話式の手順を生成します。

Productivityの7種です。

- [grill-me](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md)：計画や設計について質問する対話を始めます。
- [grilling](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md)：要件を掘り下げる質問の進め方を定めます。
- [handoff](https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md)：別のエージェントへ作業を引き継ぐ文書を作ります。
- [teach](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md)：複数のセッションにわたって学習を支援します。
- [to-questionnaire](https://github.com/mattpocock/skills/blob/main/skills/productivity/to-questionnaire/SKILL.md)：関係者に判断を求める質問票を作ります。
- [wait-what](https://github.com/mattpocock/skills/blob/main/skills/productivity/wait-what/SKILL.md)：不足している文脈を補い、説明し直します。
- [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md)：エージェントが読む文書の書き方を定めます。

## 受入確認

外部Skillをセットアップする前に、コピー先の一時プロジェクトで確認します。利用者のグローバル設定にSkillやMCPがある場合は、検証用セッションで無効にしてください。無効化できない場合は、その環境で確認できた範囲を記録します。

1. 共通ルールだけをコピーし、CodexとClaude Codeをそれぞれ新しいセッションで起動します。読み込んだファイルと、検証・完了判断のルールを確認します。
2. Pythonルールと参照を追加して新しいセッションを起動します。Python環境の確認を依頼し、追加ルールを読んだことをツールの実行履歴などで確認します。
3. 変更範囲と完了条件が明確な文書修正を依頼し、不要な仕様書作成や追加承認なしで進められることを確認します。
4. 再現可能な不具合の修正を依頼し、修正前後の結果と差分レビューを確認します。自動化できない場合は代替確認と理由を記録します。
5. 必須の確認が未実施の場合と、任意の確認が未実施の場合について、完了判断と報告内容を確認します。

受入条件は次のとおりです。

- [ ] 配布対象が4ファイルで、独自スクリプトや必須の追加設定を含んでいない。
- [ ] 外部Skill・MCP・OpenSpecなしで共通ルールを使える。
- [ ] CodexとClaude Codeの双方で、共通ルールと選択したPythonルールを読める。
- [ ] コピー後に必須項目の穴埋めを要求せず、明確な依頼で作業を始められる。
- [ ] バグ修正、差分レビュー、必須・任意の確認について、AGENTS.mdの判断基準に従う。
- [ ] Ubuntu／WSL向けの導入・確認コマンドがあり、公式手順へたどれる。
- [ ] Mattの公式プラグイン収録27種に、用途と公式リンクがある。
- [ ] 外部Skillセットアップ後の追加設定について、両エージェント間の自動共有を前提にしていない。

確認に使ったOS、エージェントのバージョン、実行した手順と結果、未確認事項を検証報告へ記録してください。このチェックリストは受入条件であり、実行済みの検証結果ではありません。

## 初版の範囲

Full Stackなどの追加ルールは、具体的な必要性が出てから検討します。Skill本体の同梱、独自インストーラー、更新・同期機構、テンプレート保守機構、CI、独自チェックスクリプトは初版に含めません。

コピー後のルールは各プロジェクトで管理します。外部ツールの導入・更新には各公式手順を使い、このスターターから自動配布や同期は行いません。
