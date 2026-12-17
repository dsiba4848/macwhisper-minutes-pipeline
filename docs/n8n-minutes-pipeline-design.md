# 議事録パイプライン設計メモ

## 全体構成

MacWhisper Pro が録音・文字起こしを行い、話者付きの Markdown（Speakers.md 形式）を保管庫の `MacWhisper Audio` に自動で書き出します。n8n がその書き出しを検知して整形とプロンプト作成を行い、ローカル LLM（LM Studio / Bionic）が生成した議事録を Obsidian に保存します。

## ワークフロー

```
Local File Trigger → Filter Markdown → Read Transcript File → Extract
   ├→ Write Transcript File（MacWhisper Text）
   └→ Build Prompt → Bionic Chat Completions → Extract Minutes
         → Write Minutes File（MacWhisper Minutes）
                      └（接続できないとき）→ Retry Gate → Wait 1 min → Resend Request
                                              → Bionic Chat Completions に戻る
```

| ノード | 役割 |
|---|---|
| Local File Trigger | `MacWhisper Audio` へのファイル追加を検知（folder / add / awaitWriteFinish） |
| Filter Markdown | `.md` 以外（音声ファイルなど）を除外 |
| Read Transcript File | 書き出された Speakers.md を読み込む |
| Extract | 話者ラベル（`**名前**` の行）ごとに本文をまとめ、参加者一覧・タイトル・保存先を作る。AI 要約形式のファイルは除外 |
| Write Transcript File | 整形した文字起こしを `MacWhisper Text/<タイトル>.md` に保存 |
| Build Prompt | 議事録のルールと出力形式をプロンプトにする |
| Bionic Chat Completions | ローカル LLM の API を呼ぶ。失敗したときはエラー出力（On Error: Continue using error output）に流す |
| Retry Gate / Wait 1 min / Resend Request | LLM に接続できないとき、1 分待って同じリクエストを送り直す。10 回失敗したら実行をエラーで止める |
| Extract Minutes | 議事録本文に、参加者（話者ラベル）と文字起こしノートへのリンクを機械的に付ける |
| Write Minutes File | `MacWhisper Minutes/<タイトル> - Summary.md` に保存 |

- 参加者一覧は LLM に書かせず、話者ラベルから機械的に入れます。
- `MacWhisper Audio` の書き出し元ファイルは削除しません。
- 書き出し名「Meeting - Chrome 2026-01-01 10_00_00」は、タイトル「Meeting - Chrome - 2026-01-01 10:00」に揃えます。
- 議事録の見出しは「概要」「決定事項」「ポイント」「ToDo」「未決定・保留事項」です。

## 設定値

| 項目 | 値 |
|---|---|
| n8n | 127.0.0.1:5678（LaunchAgent: `ai.n8n.local.plist`） |
| LLM API | http://127.0.0.1:1234/v1/chat/completions（LaunchAgent: `ai.lmstudio.server.plist`） |
| モデル ID | google/gemma-4-e4b |
| temperature | 0.2 |
| max_tokens | 4096 |
| reasoning_effort | none |
| chat_template_kwargs | enable_thinking: false |
| ttl | 300（5 分使われなければモデルを解放） |
| HTTP タイムアウト | 900000 ms |
| ワークフロー設定 | executionOrder: v1、binaryMode: separate |

- 思考モードは、オンにすると生成に時間がかかりすぎるためオフにしています。
- モデル ID や思考の制御方法は、LLM サーバーやモデルによって異なります。API のモデル一覧は `GET /v1/models` で確認できます。
- プロンプトは Build Prompt に含まれます。`meeting-minutes-skill/` の SKILL.md と glossary.md は手動で議事録を作るときのもので、ワークフローからは読み込みません。用語を増やすときは、Build Prompt の用語リストと glossary.md の両方を更新します。

## LLM サーバー

`ai.lmstudio.server.plist` は、ログイン時と 1 分ごとにサーバーが応答するかを確かめ、止まっていれば次のコマンドで起動します。LM Studio のアプリを終了するなどしてサーバーが止まっても、1 分以内に起動し直します。

```bash
~/.lmstudio/bin/lms server start --port 1234 --bind 127.0.0.1
```

`--bind` を省略した場合も待ち受けは 127.0.0.1 です。`--port` を省略すると前回使ったポートで起動します。公式 CLI 仕様: https://lmstudio.ai/docs/cli/serve/server-start

## n8n

npm でインストールし、`ai.n8n.local.plist` で常駐させます。

```bash
brew install node
npm install -g n8n@stable   # セキュリティ修正の入った安定版
```

更新通知を止めているため、[n8n のセキュリティアドバイザリ](https://github.com/n8n-io/n8n/security/advisories) を定期的に確認し、同じコマンドで更新します。更新前に n8n を止めて `~/.n8n` をバックアップしてください。

LaunchAgent の環境変数は次のとおりです。

| 変数 | 値 | 目的 |
|---|---|---|
| N8N_LISTEN_ADDRESS | 127.0.0.1 | 外部から接続させない |
| N8N_PORT | 5678 | |
| N8N_RESTRICT_FILE_ACCESS_TO | 保管庫のパス | ファイルの読み書きを保管庫の中に限定 |
| N8N_SAMESITE_COOKIE | strict | ログインの Cookie を同じサイトからのリクエストにだけ送る |
| NODES_EXCLUDE | `["n8n-nodes-base.executeCommand"]` | Execute Command だけを無効にし、Local File Trigger を使えるようにする |
| N8N_DIAGNOSTICS_ENABLED | false | 外部通信の抑止（下記） |
| N8N_VERSION_NOTIFICATIONS_ENABLED | false | 同上 |
| N8N_TEMPLATES_ENABLED | false | 同上 |
| EXTERNAL_FRONTEND_HOOKS_URLS | 空文字 | 同上 |
| N8N_DIAGNOSTICS_CONFIG_FRONTEND | 空文字 | 同上 |
| N8N_DIAGNOSTICS_CONFIG_BACKEND | 空文字 | 同上 |
| TZ | Asia/Tokyo | 議事録の作成日時を日本時間にする |
| PATH | Homebrew を含むパス | `n8n` と `node` を見つけるため |

n8n 2.0 以降は、Local File Trigger と Execute Command が初期状態で無効です。このワークフローは Local File Trigger を使うため、`NODES_EXCLUDE` で Execute Command だけを除外します。

plist を変更したら、`launchctl bootout` と `launchctl bootstrap` で読み込み直します。環境変数が反映されたかは、次で確認できます。

```bash
launchctl print gui/$(id -u)/ai.n8n.local | grep -E 'N8N_|NODES_|EXTERNAL_' | grep -viE 'KEY|SECRET|PASSWORD|TOKEN'
```

## 会議データを外に出さないための条件

会議の音声・文字起こし・議事録が通る経路と、外に出ないための条件は次のとおりです。

| 経路 | 外に出ないための条件 |
|---|---|
| 録音・文字起こし（MacWhisper） | ローカルのモデルで文字起こしする。クラウド文字起こし・DeepL 翻訳を使わない |
| MacWhisper の AI 機能 | 使わないか、接続先を Mac 上の AI（LM Studio など）だけにする。クラウドの AI サービスの API キーを登録しない |
| n8n → LLM | 送信先は 127.0.0.1:1234 だけ。n8n に外部サービスの認証情報を登録しない |
| LLM（LM Studio） | `model` に Mac 上のモデルを指定する。クラウドモデル・外部 API モデルを使わない |
| 保存（Obsidian の保管庫） | 保管庫を iCloud などの同期フォルダに置かない。Obsidian Sync や外部と通信するプラグインを使わない |
| 待ち受け | LM Studio と n8n は 127.0.0.1 だけで待ち受ける（`lsof -nP -iTCP -sTCP:LISTEN` で確認） |

各アプリのアップデート確認、ライセンス認証、モデルのダウンロードなどの通信は残りますが、会議データは含みません。オンライン会議サービス自体の通信は対象外です。

## 会議データが残る場所

すべて Mac の中ですが、保管庫以外にもコピーが残ります。FileVault でディスクを暗号化し、バックアップ先も含めて保存期間とアクセス権を決めてください。

| 場所 | 中身 |
|---|---|
| 保管庫の `MacWhisper Audio` / `MacWhisper Text` / `MacWhisper Minutes` | 音声、Speakers.md、整形済みの文字起こし、議事録 |
| `~/.n8n/database.sqlite` | n8n の実行履歴（文字起こしの全文、プロンプト、議事録） |
| `~/.n8n/storage` | 実行時に読み込んだ Speakers.md のコピー |
| LM Studio のサーバーログ | API に送られたリクエストの一部（会議タイトルやプロンプトの冒頭） |
| MacWhisper のアプリ内のデータ | 録音と文字起こしの履歴 |

## 外部通信の抑止

`N8N_DIAGNOSTICS_ENABLED` から `N8N_DIAGNOSTICS_CONFIG_BACKEND` までの 6 項目は、[n8n 公式の隔離設定](https://docs.n8n.io/hosting/configuration/configuration-examples/isolation/) に基づきます。止まるのは n8n 自身の診断情報・更新通知・テンプレート取得の通信です。更新通知を止めた分、セキュリティ更新は手動で確認します。

専用の n8n で不要な場合は、次の設定も検討してください（他のワークフローで使っている機能は事前に確認）。

```bash
N8N_COMMUNITY_PACKAGES_ENABLED=false
N8N_BLOCK_ENV_ACCESS_IN_NODE=true
N8N_BLOCK_FILE_ACCESS_TO_N8N_FILES=true
N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true
EXECUTIONS_DATA_SAVE_ON_SUCCESS=none
EXECUTIONS_DATA_SAVE_ON_ERROR=none
EXECUTIONS_DATA_SAVE_ON_PROGRESS=false
EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS=false
```

n8n の実行履歴には、読み込んだ Speakers.md、整形後の文字起こし全文、LLM に送ったプロンプト、生成された議事録が保存されます。実行履歴を保存しない設定にすると、うまく動かなかったときの調査や再実行ができなくなります。過去の実行履歴やバックアップは、設定を変えても自動では消えません。[実行履歴の設定](https://docs.n8n.io/hosting/configuration/environment-variables/executions/) / [セキュリティ設定](https://docs.n8n.io/hosting/configuration/environment-variables/security/) / [ノード設定](https://docs.n8n.io/hosting/configuration/environment-variables/nodes/)

### ネットワーク側の対策

環境変数だけでは、すべての外部接続を禁止できません。より厳しく運用する場合は、Little Snitch などの送信側ファイアウォールで MacWhisper、n8n（node のプロセス）、LM Studio、Obsidian の通信を制限し、必要なループバック通信（127.0.0.1、使う場合は ::1）だけを許可します。共有の Node.js やブラウザ全体を不用意に遮断しないよう、他の用途への影響も確認してください。

MacWhisper のクラウド文字起こし・外部 AI、Obsidian の同期や外部連携プラグイン、クラウドバックアップは使わない構成です。モデルの取得や更新などで通信が必要な場合は、機密データを扱わない時間に限定し、作業後に制限を戻します。

## 動作確認

1. LM Studio と n8n が 127.0.0.1 で待ち受けていること、n8n の環境変数が反映されていることを確認します。
2. テスト用の録音（YouTube などの公開動画を再生して録音したもの）で、文字起こしノートと議事録が保存され、書き出し元のファイルが残ることを確認します。
3. ネットワークを切断した状態でも、録音済みのデータから議事録を作れることを確認します。
4. 同期・バックアップ、保存先の権限、実行履歴の保存期間とアクセス権を確認します。

この手順は設定と確認の方法を示すもので、利用者の環境での通信の遮断を保証するものではありません。オンライン会議サービス自体への音声送信は対象外です。

参考: https://docs.n8n.io/ / https://lmstudio.ai/docs/developer
