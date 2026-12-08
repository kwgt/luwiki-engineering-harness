# Luwiki エンジニアリングハーネスの導入

## 概要

このガイドでは、稼働中の Luwiki へのハーネス投入手順を記述します。ハーネスの投入には `kwgt/luwiki-injector` を用いますのであらかじめ実行できる状態にしておいてください。

## 手順

以下のように `luwiki-injector` でハーネスの投入を行います。実行時にBasic認証のパスワードを入力を求められるので入力してください。

- Windows（PowerShell）の場合:  
    ```powershell
    $env:LUWIKI_USER = "{{ユーザ名}}"
    luwiki-injector.exe --mode error kwgt/luwiki-engineering-harness "{{サーバURL}}"
    ```
- Linux の場合:  
    ```sh
    LUWIKI_USER="{{ユーザ名}}" luwiki-injector --mode error kwgt/luwiki-engineering-harness "{{サーバURL}}"
    ```

上記のプレースホルダは以下のように展開してください。
- ユーザ名: Luwiki に Basic 認証でログインでき、ページの作成・編集権限を持つユーザの名前です。
- サーバURL: Luwiki のベース URL です。たとえば `https://luwiki.local/wiki` で閲覧している場合は、`https://luwiki.local` を指定します。

投入結果を確認し、ブラウザで `/ワークエリア` と `/リソース類` を開いてください。ミッションの開始方法は `USE_HARNESS.md` を参照してください。

## 補足

### 実行ファイルをまだ用意していない場合

- luwiki-injector は、Windows x64 用の ZIP または Linux の CPU に合った `.tar.gz` を取得し、展開します。実行ファイルは PATH の通った場所に置いてください。Windows で展開先から直接実行する場合は、PowerShell でそのフォルダを開き、`luwiki-injector.exe` を `.\luwiki-injector.exe` に置き換えます。[luwiki-injector の配布ファイル](https://github.com/kwgt/luwiki-injector/releases)
- Luwiki が未導入の場合は、配布ファイルを取得し、初回起動の手順に従ってブラウザでログインできる状態にします。[Luwiki の配布ファイル](https://github.com/kwgt/luwiki/releases) · [初回起動](https://github.com/kwgt/luwiki#初回起動) · [Windows サービスの設定](https://github.com/kwgt/luwiki/blob/main/SERVICE_SETUP.md)

### 既存ページがある場合

`--mode error` は同じパスにページがあると停止します。途中まで投入されたページが残るため、再実行前に投入結果と Wiki 上のページを確認してください。既存のハーネスを更新する場合は、バックアップを取り、Wiki 上の編集との差分を確認してから `--mode update` を使います。[injector の復旧手順](https://github.com/kwgt/luwiki-injector/blob/main/docs/RECOVERY.md)

### 認証設定を変更する場合

injector の TOML 設定に Basic 認証のユーザ名があれば、`LUWIKI_USER` は省けます。Bearer 認証で投入する場合は、Basic 認証の設定を外し、投入先への `read,create,update` スコープを持つトークンを `LUWIKI_TOKEN` で渡します。[injector の認証設定](https://github.com/kwgt/luwiki-injector/blob/main/docs/USAGE.md)

### AI エージェントが未接続の場合

Luwiki の MCP 機能を有効にし、クライアントに `local_wiki` として登録します。接続先はサーバ URL の末尾に `/mcp` を付けた URL です。トークンの発行、クライアントの接続、証明書の設定は Luwiki の手順を参照してください。[MCP の設定](https://github.com/kwgt/luwiki/blob/main/MCP_SETUP.md) · [Luwiki スキルの設定](https://github.com/kwgt/luwiki/blob/main/SKILL_SETUP.md)
