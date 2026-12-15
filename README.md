# coding-agent-starter

CodexとClaude Codeで使う作業ルールを、新しいプロジェクトへコピーして使うスターターです。共通ルールは言語やフレームワークを指定せず、外部SkillやMCPがなくても使えます。必要なツールは利用者が手動で導入します。

収録ファイルは次の4つです。

- [AGENTS.md](AGENTS.md)：要件確認、変更、検証、レビュー、完了報告の共通ルール。
- [CLAUDE.md](CLAUDE.md)：Claude Codeから共通ルールを読むための参照。
- [rules/python/AGENTS.md](rules/python/AGENTS.md)：Python環境の混在防止と、依存関係・検証の追加ルール。
- README.md：ルールと任意ツールの導入・利用手順。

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

`cp -n`は既存ファイルを上書きしません。導入先に同名のファイルがあれば、既存の指示を残して必要なルールだけを手動で統合してください。配布時のCLAUDE.mdは、同じ階層のAGENTS.mdを参照する`@AGENTS.md`の1行です。

### 共通ルールの読込確認

導入先のルートで新しいセッションを開始し、「必須の確認を実行できなかった場合、作業全体を完了扱いにできますか。根拠となる指示ファイルも示してください」と尋ねます。共通ルールでは、必須の確認が失敗または未実施なら完了扱いにしません。

- **Codex** では、起動したディレクトリと回答の参照先を照合します。同じ階層の空でない`AGENTS.override.md`は`AGENTS.md`より優先されます。プロジェクトのルートから作業ディレクトリまでの指示が合計の読込上限（`project_doc_max_bytes`）に達すると、末尾のルールが欠ける場合があります。[Codexの読込仕様](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Claude Code** では`/memory`で指示ファイルの場所を確認し、導入先のCLAUDE.mdに`@AGENTS.md`があるか照合します。[Claude Codeのメモリ管理](https://code.claude.com/docs/en/memory)

回答が想定と違う場合は、上位階層や作業対象のサブディレクトリにある指示との競合も確認します。既存の指示を削除せず、参照先や重複を整理してから、新しいセッションで再確認して作業を始めてください。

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

新しいセッションで、Pythonの依存関係を変更するときに何を確認するか尋ねます。`rules/python/AGENTS.md`の読込履歴と、依存関係の宣言とロックファイルの整合を保つという回答を確認してください。読み込まれない場合は、ルートの参照条件とコピー先のパスを照合します。

## コピー後の管理

コピーしたルールは導入先のプロジェクトで管理し、必要に応じて編集してください。スターター側の変更はコピー先へ自動反映されません。外部ツールやSkillの導入・更新には各公式手順を使います。

## 任意の開発ツール

必要なものだけ公式手順で導入します。先にプロジェクトの指定バージョンと既存の設定を確認してください。導入・更新が失敗したら、原因を解消するまで後続の設定に進みません。以前のバージョンが起動する場合もあるため、導入処理の成功と、実際に使われるバージョンの両方を確認します。

| ツールと公式手順 | 用途と設定範囲 | 導入後の確認 |
| --- | --- | --- |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Python環境や依存関係を管理します。Python追加ルールだけなら導入は任意です。 | `uv --version` |
| [Node.js](https://nodejs.org/en/download) | JavaScriptの開発やNode.jsを必要とするツールに使います。 | `node --version`、`npm --version` |
| [GitHub CLI](https://cli.github.com/) | ターミナルからIssueやPRを操作します。認証先のアカウントを確認してください。 | `gh --version`、[認証状態](https://cli.github.com/manual/gh_auth_status)を`gh auth status`で確認 |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/installation.md) | 仕様や変更計画を管理します。[初期設定](https://github.com/Fission-AI/OpenSpec/blob/main/docs-lab/start/setup.md)ではプロジェクト内の仕様ファイルと、ユーザー共通またはプロジェクト専用のSkillの配置先を確認します。 | `openspec --version`、初期設定後は`openspec/`とSkillの配置先を確認 |

## 任意のMCP

MCPを使うと、エージェントから外部の検索・編集機能を利用できます。追加前に各クライアントのプラグインとMCPの登録一覧を調べ、同じ機能の二重登録を避けてください。ユーザー共通の設定は他のプロジェクトにも影響します。

- **Context7** はライブラリの最新ドキュメントを検索します。[Codex](https://github.com/upstash/context7/blob/master/docs/clients/codex.mdx)・[Claude Code](https://github.com/upstash/context7/blob/master/docs/clients/claude-code.mdx)の公式手順で、プラグインの適用範囲と認証先を確認します。導入方法によってはユーザー設定やプロジェクトの指示ファイルも変わります。新しいセッションでライブラリ名と機能を指定し、Context7の検索結果を確認します。
- **[Serena](https://github.com/oraios/serena)** はコードをシンボル単位で検索・編集します。[クライアント設定](https://github.com/oraios/serena/blob/main/docs/02-usage/030_clients.md)では、ユーザー共通のMCP設定を変更する場合があります。接続後は対象プロジェクトを有効にし、既知のシンボルを検索して参照先を確認します。プロジェクト内に生成された`.serena/`の設定やメモリも確認してください。

## Matt PocockのSkills

要件整理、調査、実装などの進め方をエージェントに伝える任意のプラグインです。

### 導入と設定範囲

[公式の導入・更新手順](https://github.com/mattpocock/skills)に従い、利用するクライアントごとに導入します。ユーザー共通のプラグインとプロジェクト内の既存Skillを先に調べ、同じSkillを重複して導入しないでください。導入後はCodexの`codex plugin list`、Claude Codeの`/plugin`で有効なプラグインを確認します。

[プロジェクトの初期設定](https://github.com/mattpocock/skills/blob/main/skills/engineering/setup-matt-pocock-skills/SKILL.md)は、対象プロジェクトでどちらか一方のクライアントから実行します。`docs/agents/`などに設定ファイルが作られ、ルートの指示ファイルも更新されます。GitHubやGitLabにラベルを追加する場合は、実行前に対象リポジトリと追加内容を確認してください。

### 両エージェントで設定を共有する

セットアップはCLAUDE.mdがあればそちらを優先して編集します。両方のエージェントで使う設定は、導入先のAGENTS.mdにまとめます。外部Skillの指示と既存のルールが競合する場合は、既存の操作許可・作業範囲・プロジェクト固有の制約を優先してください。

1. セットアップ前後の差分を確認し、CLAUDE.mdの`## Agent skills`節と、そこから参照するファイルを確認します。
2. 共通の設定をAGENTS.mdの`## Agent skills`節へ移します。既に節があれば、参照先や内容を比較して一つに統合します。
3. 統合した部分だけをCLAUDE.mdから削除し、`@AGENTS.md`とClaude Code固有の指示を残します。
4. 両方で新しいセッションを開始し、課題の管理先や用語集の場所を尋ねます。回答と参照先が実際の設定に一致するか確認してください。

再セットアップでCLAUDE.mdに同じ節が再作成された場合も、差分を照合して上の手順で統合します。設定は自動同期されません。

### Skill一覧

2026年12月16日に[公式プラグイン定義](https://github.com/mattpocock/skills/blob/main/.claude-plugin/plugin.json)の27種を確認しました。プラグインに含まれない`in-progress`と`misc`のSkillは掲載対象外です。最新の収録内容と呼び出し方法は、各公式リンクを参照してください。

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
