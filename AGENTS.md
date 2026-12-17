# 構築手順（AI エージェント向け）

このファイルは、利用者からこのリポジトリを渡された AI エージェントが、利用者の Mac に議事録パイプラインを構築するための手順です。全体像は [README.md](README.md)、設定値の詳細は [docs/n8n-minutes-pipeline-design.md](docs/n8n-minutes-pipeline-design.md) を参照してください。

## 守ること

- **【利用者の作業】と書いた手順は、AI が代わりに行わない。** 何をすればよいかを利用者に伝え、完了の返事を受けてから次へ進む。アプリの購入・インストール・ライセンス登録、各アプリの画面での設定、macOS の許可、n8n のアカウント作成がこれに当たる。
- 有料のアプリ（MacWhisper Pro は買い切りの有料版）を含むことを、最初に利用者へ伝える。
- `USERNAME` は `whoami` の結果に置き換える。Obsidian の保管庫のパスは推測せず、利用者に確認する（例では `/Users/USERNAME/Documents/Obsidian`）。
- 既存のファイル（`~/Library/LaunchAgents` の plist など）を上書きする前に、ホームフォルダなど LaunchAgents 以外の場所にバックアップする。
- パスを書き換えた作業用のファイルは、リポジトリにコミットしない（`*.local.*` は `.gitignore` の対象）。
- 認証情報や会議の録音・文字起こし・議事録を読み取ったり、外部に送ったりしない。動作確認にはテスト用の録音だけを使う。
- 各手順の「確認」を実行し、期待どおりでなければ先へ進まず、結果を利用者に報告する。
- コマンドを実行できない環境（チャットのみ）の場合は、コマンドを一つずつ示して利用者に実行してもらい、結果を受け取ってから次へ進む。利用者にパスワード・API キー・トークン・会議の内容を貼り付けるよう求めない。

## 0. 事前確認

```bash
sw_vers; uname -m            # macOS と Apple Silicon（arm64）
whoami
which brew node n8n          # 未インストールのものは後の手順で用意
ls ~/.lmstudio/bin/lms       # LM Studio の CLI
lsof -nP -iTCP:1234 -sTCP:LISTEN; lsof -nP -iTCP:5678 -sTCP:LISTEN   # ポートの使用状況
```

利用者に次を確認する。

- Obsidian の保管庫の場所
- メモリ容量（24GB で動作確認済み。少ない場合は利用者と相談する）

## 1. アプリの用意【利用者の作業】

利用者に次を依頼する。

1. MacWhisper Pro を購入・インストールする。
2. Obsidian をインストールし、保管庫を作る（既存の保管庫でもよい）。
3. LM Studio をインストールし、Gemma 4 E4B をダウンロードする。
4. Homebrew が入っていなければインストールする。

## 2. 保管庫のフォルダを作る

```bash
VAULT="/Users/USERNAME/Documents/Obsidian"   # 利用者に確認したパス
mkdir -p "$VAULT/MacWhisper Audio" "$VAULT/MacWhisper Text" "$VAULT/MacWhisper Minutes"
```

## 3. LM Studio のサーバー

1. `ai.lmstudio.server.plist` の `USERNAME` を置き換えて `~/Library/LaunchAgents/ai.lmstudio.server.plist` に置く。ポート 1234、待ち受けは 127.0.0.1。1 分ごとにサーバーが応答するかを確かめ、止まっていれば起動し直す。
2. 読み込む。

```bash
P=~/Library/LaunchAgents/ai.lmstudio.server.plist
plutil -lint "$P"
launchctl bootout gui/$(id -u) "$P" 2>/dev/null; launchctl bootstrap gui/$(id -u) "$P"
```

**確認**

```bash
curl -s http://127.0.0.1:1234/v1/models     # Gemma 4 E4B の ID（例: google/gemma-4-e4b）が表示される
lsof -nP -iTCP:1234 -sTCP:LISTEN            # 127.0.0.1 で待ち受けている
```

モデル ID が `google/gemma-4-e4b` と違う場合は、手順 5 でワークフローの Build Prompt の `model` を書き換える。

## 4. n8n

1. インストールする（利用者の了承を得てから実行する）。

```bash
brew install node
npm install -g n8n@stable   # セキュリティ修正の入った安定版
n8n --version
which n8n     # テンプレートは /opt/homebrew/bin/n8n。違う場合は plist の ProgramArguments を合わせる
```

インストールしたバージョンに未修正の脆弱性がないか、[n8n のセキュリティアドバイザリ](https://github.com/n8n-io/n8n/security/advisories) で確認し、結果を利用者に伝える。

2. `ai.n8n.local.plist` の `USERNAME` と保管庫のパス（`N8N_RESTRICT_FILE_ACCESS_TO`）を置き換えて `~/Library/LaunchAgents/ai.n8n.local.plist` に置く。テンプレートには次の設定が入っている。
   - 待ち受けを 127.0.0.1:5678 に限定
   - ファイルの読み書きを保管庫の中に限定
   - ログインの Cookie を同じサイトからのリクエストにだけ送る（`N8N_SAMESITE_COOKIE=strict`）
   - `NODES_EXCLUDE` で Execute Command だけを無効にする（n8n 2.0 以降は Local File Trigger も初期状態で無効なため、このワークフローではこの設定が必須）
   - 診断情報・更新通知・テンプレート取得の外部通信を止める 6 項目
3. 読み込む。

```bash
P=~/Library/LaunchAgents/ai.n8n.local.plist
plutil -lint "$P"
launchctl bootout gui/$(id -u) "$P" 2>/dev/null; launchctl bootstrap gui/$(id -u) "$P"
```

**確認**（起動直後はつながらないことがあるので、数十秒待ってから実行する）

```bash
curl -s http://127.0.0.1:5678/healthz      # {"status":"ok"}
lsof -nP -iTCP:5678 -sTCP:LISTEN           # 127.0.0.1 で待ち受けている
launchctl print gui/$(id -u)/ai.n8n.local | grep -E 'N8N_|NODES_|EXTERNAL_' | grep -viE 'KEY|SECRET|PASSWORD|TOKEN'
```

## 5. ワークフローの準備とインポート

1. AI が `macwhisper-minutes.workflow.json` をコピーして `macwhisper-minutes.workflow.local.json` を作り、次を書き換える。
   - Local File Trigger の `path`：`<保管庫>/MacWhisper Audio`
   - Extract のコード内の `vault`：保管庫のパス
   - 手順 3 でモデル ID が違った場合は、Build Prompt の `model`
2. 【利用者の作業】ブラウザで http://127.0.0.1:5678 を開き、初回のアカウントを作る。
3. 【利用者の作業】ワークフローの画面のメニューから、`macwhisper-minutes.workflow.local.json` をインポートする（Import from File）。ノードの一覧に Local File Trigger が無い、または無効と表示される場合は、手順 4 の `NODES_EXCLUDE` が反映されていない。

## 6. MacWhisper の設定【利用者の作業】

利用者に次を依頼する。画面上の項目名はバージョンによって異なるため、目的を伝える。

- 文字起こしにローカルのモデル（例: Whisper Large v3 系）を使う。
- 話者の識別を有効にする。
- 文字起こしを、話者付きの Markdown（Speakers.md 形式）で `<保管庫>/MacWhisper Audio` に自動で書き出す。
- クラウドの文字起こし（Groq、ElevenLabs、Deepgram など）と DeepL 翻訳は使わない。
- AI 機能（AI プロンプト・AI 要約）は使わないか、接続先を LM Studio など Mac 上の AI だけにする。OpenAI などクラウドの AI サービスの API キーは登録しない。議事録は n8n が作るので、MacWhisper の AI 要約は不要。
- 録音に必要なマイクや画面収録などの許可を、macOS の求めに応じて与える。

## 7. テスト

1. 【利用者の作業】n8n でワークフローを開き、手動実行（Execute Workflow）でファイルの追加を待つ状態にする。
2. 【利用者の作業】短いテスト録音を作る。YouTube などの公開動画を再生して MacWhisper で録音すると、実際の会議データを使わずに試せる。
3. AI が結果を確認する。
   - `<保管庫>/MacWhisper Text` に整形済みの文字起こし、`<保管庫>/MacWhisper Minutes` に `<タイトル> - Summary.md` ができている。
   - 議事録に「概要」「決定事項」「ポイント」「ToDo」「未決定・保留事項」の見出しがあり、参加者（話者ラベル）が入っている。
   - `MacWhisper Audio` の書き出し元ファイルが残っている。
4. 【利用者の作業】問題がなければ、n8n でワークフローを公開（Publish）する。公開後にもう一度テスト録音で確認する。

## 8. 会議データが外に出ない設定の確認

この構成の目的は、会議の音声・文字起こし・議事録を Mac の外に送らないことである。次をすべて確認し、結果を利用者に報告する。【利用者の作業】の項目は、利用者に画面で確認してもらう。

| 確認すること | 方法 |
|---|---|
| LM Studio と n8n が 127.0.0.1 だけで待ち受けている | `lsof -nP -iTCP -sTCP:LISTEN \| grep -E ':(1234\|5678) '` |
| ワークフローの `model` が Mac 上にダウンロードしたモデルである | `curl -s http://127.0.0.1:1234/v1/models` と、LM Studio のモデル一覧 |
| n8n に外部サービスの認証情報を登録していない | n8n の Credentials 画面 |
| n8n のインスタンスレベルの MCP アクセスがオフ【利用者の作業】 | 設定 → Instance-level MCP |
| MacWhisper のクラウド文字起こし・DeepL・クラウドの AI サービスを使っていない【利用者の作業】 | MacWhisper の設定画面 |
| 保管庫が同期フォルダの中にない。「書類」の中なら iCloud の「デスクトップと書類フォルダ」がオフ【利用者の作業】 | システム設定 → Apple アカウント → iCloud → iCloud Drive |
| Obsidian の Sync や、外部と通信するプラグインを使っていない【利用者の作業】 | Obsidian の設定画面 |
| LM Studio のクラウドモデル・外部 API モデルを、ワークフローで使っていない【利用者の作業】 | LM Studio の設定画面 |

各アプリのアップデート確認やライセンス認証の通信は残るが、会議データは含まない。

## うまくいかないとき

| 症状 | 確認すること |
|---|---|
| Local File Trigger がノード一覧に無い | `NODES_EXCLUDE` が環境変数に入っているか。plist を変えたら bootout → bootstrap で読み込み直す |
| ファイルの読み書きで権限エラー（EPERM など） | `N8N_RESTRICT_FILE_ACCESS_TO` が保管庫を含むか。macOS のプライバシーとセキュリティで、フォルダへのアクセスが拒否されていないか |
| 議事録が空、または終わらない | Build Prompt の `model` が `/v1/models` の ID と一致しているか。`enable_thinking: false` と `reasoning_effort: 'none'` が入っているか。メモリが足りているか |
| LLM に接続できない | `curl -s http://127.0.0.1:1234/v1/models` が応答するか。Bionic Chat Completions の URL のポートが LM Studio と同じか。ワークフローは 1 分おきに最大 10 回やり直すので、その間に議事録ができることもある。最後まで失敗した実行は、サーバーを起動してから n8n の実行履歴で Retry する |
| 再起動直後に n8n につながらない | 起動に時間がかかる。数十秒待ってから `/healthz` を確認する |
| 同じ会議の議事録が 2 回できる | 同じフォルダを監視するワークフローが複数公開されていないか |

## 完了時に利用者へ報告すること

- 置き換えたパスとモデル ID、インストールした n8n のバージョン
- 手順 8 の確認結果
- 各「確認」の結果
- 利用者に依頼した作業のうち、未完了のもの
- n8n の実行履歴に文字起こしと議事録の全文が残ること（保存しない設定は設計メモを参照）
