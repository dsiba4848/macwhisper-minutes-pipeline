# MacWhisper × n8n 議事録自動化パイプライン

会議を MacWhisper Pro で録音・文字起こしすると、n8n が書き出しファイルを検知し、Mac 上のローカル LLM（LM Studio / Bionic）が日本語の議事録を作って Obsidian に保存します。文字起こしから議事録の保存まで、すべて Mac の中で完結します。

このリポジトリは、**AI にこのリポジトリ（URL）を渡して、自分の Mac に同じ環境を構築してもらう**ことを前提にした公開テンプレートです。構築の手順は [AGENTS.md](https://github.com/dsiba4848/macwhisper-minutes-pipeline/blob/main/AGENTS.md) にまとめています。ワークフローはファイル監視方式の 1 本だけで、以前の版にあった Route A / Route B の区別はありません。

## 処理の流れ

```
会議（録音）
  → MacWhisper Pro：ローカルで文字起こし、話者付き Markdown（Speakers.md 形式）を自動書き出し
  → n8n：書き出しを検知し、話者ごとに整形して文字起こしノートを保存、プロンプトを作成
  → LM Studio（ローカル LLM）：議事録を生成
  → Obsidian：議事録を保存（文字起こしノートへのリンク付き）
```

Obsidian の保管庫には次の 3 つのフォルダを使います。

| フォルダ | 中身 |
|---|---|
| `MacWhisper Audio` | MacWhisper の書き出し先（音声と Speakers.md）。n8n はここを監視し、ファイルは削除しません |
| `MacWhisper Text` | n8n が整形した文字起こしノート |
| `MacWhisper Minutes` | 生成された議事録（`<タイトル> - Summary.md`） |

## 動作確認済みの環境（2026 年 12 月時点）

| 項目 | 内容 |
|---|---|
| Mac | Apple Silicon、メモリ 24GB |
| n8n | 2.49.9（セルフホスト、npm でインストール、LaunchAgent で常駐） |
| ローカル LLM | LM Studio Bionic（LM Studio のサーバー機能と `lms` コマンドを使用）、Gemma 4 E4B（MLX 4bit、API のモデル ID `google/gemma-4-e4b`） |
| その他 | MacWhisper Pro、Obsidian |

- 議事録の生成は 1 回あたり 1 分前後でした（実測例）。
- メモリ 24GB の Mac では、Gemma 4 12B はメモリ不足で使えませんでした。MacWhisper と同時に動かすため、E4B を使っています。
- 議事録には思考モード（thinking）を使いません。オンにすると生成に時間がかかりすぎるためです。

## 始める前に（費用と、自分で行う作業）

**有料のアプリを含みます。** MacWhisper Pro は有料（買い切り）です。無料版で同じ機能を使えるかは確認していません。そのほかのアプリやサービスの料金・ライセンス条件は、各公式サイトで確認してください。

**アプリのインストールなどは自分で行う必要があります。** AI に任せられるのは、ターミナルのコマンドとファイルで設定できる部分です。次の作業は利用者自身が行ってください。

- アプリの購入・インストール・ライセンス登録（MacWhisper Pro、Obsidian、LM Studio、Homebrew）
- LM Studio でのモデル（Gemma 4 E4B）のダウンロード
- 各アプリの画面での設定（MacWhisper の文字起こしモデル・自動書き出し、Obsidian の保管庫作成など）
- macOS からの許可（マイク、画面収録、フォルダへのアクセスなど）
- n8n の初回アカウント作成と、ワークフローのインポート・公開（Publish）

AI に任せる作業と自分で行う作業の分担は、[AGENTS.md](AGENTS.md) に手順ごとに書いています。

## AI に構築を任せる方法

1. 上の「自分で行う作業」のうち、アプリの購入・インストールを済ませます。
2. AI にこのリポジトリの URL を渡して、構築を依頼します。例：

   ```
   次の GitHub リポジトリの AGENTS.md の手順に沿って、私の Mac に同じ議事録作成環境を構築するのを手伝ってください。
   https://github.com/dsiba4848/macwhisper-minutes-pipeline
   - まず私の Mac の状態とインストール済みのアプリを確認し、必要な作業を一つずつ案内してください。
   - 音声・文字起こし・議事録は外部のサービスに送らず、すべて Mac の中で処理・保存する構成にしてください。
   - 実際の会議データを使う前に、テスト用の録音で動作を確認してください。
   ```

3. AI から依頼された作業（画面での設定や許可）を行い、完了を伝えます。
4. 本番の会議で使う前に、テスト用の録音で動作を確認します。YouTube などの公開動画を再生して MacWhisper で録音すると、実際の会議データを使わずに試せます。

Claude Code や Codex のように、コマンドの実行やファイルの編集ができる AI を使うと手順を進めやすくなります。その場合も、AI が実行するコマンドや変更する設定を確認しながら進めてください。コマンドを実行できない AI（チャットのみ）の場合は、AI が示すコマンドを自分で実行し、結果を AI に伝えます。

AI がファイルを直接読む場合は、次の URL を使えます。

- 構築手順：https://github.com/dsiba4848/macwhisper-minutes-pipeline/blob/main/AGENTS.md
- 設計メモ：https://github.com/dsiba4848/macwhisper-minutes-pipeline/blob/main/docs/n8n-minutes-pipeline-design.md
- ワークフロー：https://github.com/dsiba4848/macwhisper-minutes-pipeline/blob/main/macwhisper-minutes.workflow.json

## 同梱ファイル

| ファイル | 内容 |
|---|---|
| [AGENTS.md](AGENTS.md) | AI エージェント向けの構築手順（自分で行う作業の指示を含む） |
| `macwhisper-minutes.workflow.json` | n8n のワークフロー |
| `ai.n8n.local.plist` | n8n を常駐させる LaunchAgent のテンプレート |
| `ai.lmstudio.server.plist` | LM Studio のサーバーを起動する LaunchAgent のテンプレート |
| `meeting-minutes-skill/` | 手動で議事録を作るときのルールと用語集（ワークフローからは読み込みません） |
| [docs/n8n-minutes-pipeline-design.md](docs/n8n-minutes-pipeline-design.md) | 構成・設定値・外部通信の抑止・確認手順 |

ファイル内の `/Users/USERNAME/` と保管庫のパス（`/Users/USERNAME/Documents/Obsidian`）は、自分の環境に合わせて書き換えます。各ファイルの ID は公開用のサンプル UUID で、認証情報ではありません。

## 会議データを外に出さないために

この構成の目的は、**会議の音声・文字起こし・議事録を Mac の外に送らない**ことです。各アプリのアップデート確認やライセンス認証などの通信は残りますが、会議データは含みません。次の条件がそろっていることを確認してください。

| 確認すること | 理由 |
|---|---|
| MacWhisper でクラウド文字起こし・DeepL 翻訳を使わない | 使うと音声や文字起こしが各社のサーバーに送られる |
| MacWhisper の AI 機能（AI プロンプト）は使わないか、接続先を LM Studio などの Mac 上の AI だけにする | OpenAI などのクラウドの AI を使うと、文字起こしが送られる。議事録は n8n が作るので、MacWhisper の AI 要約は不要 |
| 保管庫を同期フォルダに置かない（「書類」に置く場合は iCloud の「デスクトップと書類フォルダ」をオフ） | 同期されると、音声・文字起こし・議事録がクラウドに保存される |
| Obsidian の Sync や、外部と通信するプラグインを使わない | 同上 |
| ワークフローの `model` に Mac 上のモデルを指定し、LM Studio の外部 API モデル・クラウドモデルを使わない | クラウドのモデルを指定すると、プロンプト（文字起こし全文）が送られる |
| LM Studio と n8n が 127.0.0.1 だけで待ち受けている | ほかの端末から API や画面に接続させない |

`lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(1234|5678) '` で、どちらも `127.0.0.1` と表示されることを確認できます。詳細と、外部通信をさらに減らす設定は [設計メモ](docs/n8n-minutes-pipeline-design.md#会議データを外に出さないための条件) にまとめています。

## 安全に使うために

- n8n はセキュリティ修正の入った最新の安定版を使ってください。更新通知を止めているため、[n8n のセキュリティアドバイザリ](https://github.com/n8n-io/n8n/security/advisories) を定期的に確認し、手動で更新します。
- n8n のインスタンスレベルの MCP アクセスは、使わない場合はオフにします（設定 → Instance-level MCP）。
- n8n のログイン Cookie は `N8N_SAMESITE_COOKIE=strict` で、同じサイトからのリクエストにだけ送られるようにしています（LaunchAgent のテンプレートに設定済み）。
- LM Studio の API には初期設定では認証がありません。127.0.0.1 だけで待ち受けていれば外部からは使えず、ブラウザからの接続は Chrome が許可制にしています。知らないサイトで「ローカルネットワーク」への接続の許可を求められたら拒否してください。さらに守る場合は、従来の LM Studio アプリのサーバー設定で API 認証（Require Authentication）を有効にできます。
- LM Studio のサーバーが止まっていても、LaunchAgent が1分ごとに確認して起動し直し、n8n は LLM に接続できるまで1分おきに最大10回やり直します。それでも失敗した実行は、n8n の実行履歴から再実行（Retry）できます。
- 会議データは保管庫のほかに、n8n の実行履歴、LM Studio のサーバーログにも残ります（[設計メモ](docs/n8n-minutes-pipeline-design.md#会議データが残る場所)）。FileVault でディスクを暗号化し、バックアップ先も含めて保存期間とアクセス権を決めてください。
- 認証情報・実際の会議データ・個人用の用語集を Git に登録しないでください。
- 会議を録音するときは、参加者への告知・同意と、所属組織の規程に従ってください。
- アプリやモデルのバージョンが変わると、設定項目や動作が変わることがあります。すべての環境での動作を保証するものではありません。

## このリポジトリについて

個人の環境で動かしている構成を、公開用にまとめたテンプレートです。ユーザー名・保管庫の実際のパス・個人用の用語集などは含めていません。各アプリの開発元とは関係がありません。利用は自己責任でお願いします。
