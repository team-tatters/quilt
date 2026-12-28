---
title: インストール・更新・ロールバック
description: Mac、Linux デスクトップ、Windows、Linux サーバーにハブを立ち上げ、新しいバージョンに更新し、以前のバージョンにロールバックする方法。OS ごとに使える機能。
---

# インストール・更新・ロールバック

どの OS でも、ハブを立ち上げるのは同じ `hub init` です。Mac と Linux デスクトップではアプリの `This device › Install and update` がそれを画面で示し、Windows では `install.ps1` の 1 行が、画面のない Linux サーバーではシェルが呼び出します。すでに立ち上げたハブで再び実行すると更新になります。更新はまず何が変わるかを示し、設定と以前のバイナリをバックアップし、`hub rollback` で元に戻せます。

## 用意するもの

| マシン | 必要なもの |
|---|---|
| Mac | Apple シリコン。デフォルトエージェントとして使うエージェントひとつ（Claude Code・Codex・Antigravity）のインストールとログイン。ほかのデバイスとつなぐには Tailscale。コンテナのノードには Docker Desktop、VM のノードには QEMU、シェルセッションには tmux |
| Linux デスクトップ | Ubuntu 24.04（GNOME）で確認済み。エージェントひとつと Tailscale。ターミナルに画像を貼り付けるには `wl-clipboard` または `xclip`。VM のノードには KVM と QEMU、コンテナのノードには Docker |
| Windows PC | Claude Code、Tailscale。Git for Windows があれば、シェルセッションが bash で動きます |
| Linux サーバー | エージェントひとつと Tailscale。VM のノードには KVM と QEMU |
| 表示のみのコンピューターとしてつなぐサーバー | ハブに到達する経路（Tailscale など）と `curl`。エージェントは不要です |

## Mac

1. [Quilt.dmg をダウンロード](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)（Apple silicon）して開き、Quilt をアプリケーションフォルダに移します。
2. Quilt を開きます。Mac アプリは Developer ID で署名され Apple の公証を受けているため、macOS はインターネットから入手したアプリを開くかを一度だけ確認します。
3. ハブがなければ、`This device › Install and update` の初回インストールの確認画面が表示されます。デフォルトエージェント、ほかのデバイス、バックグラウンドサービス、デフォルトエージェントができることを確認し、`set up the hub` を押します。詳しい手順は [はじめに](getting-started.md) を参照してください。

VM・コンテナのノードが必要なら、同じ画面の Virtual machine nodes、Container nodes の項目が何が足りないかを示し、イメージもそこで入手できます。

同じ画面の **Permissions** の項目は、macOS が Quilt に許可したものを示します：Files and folders（フルディスクアクセス）、Screen recording（画面を撮影するエージェント）、Automation（ほかのアプリを操作するエージェント）、Local network。各行の `Open System Settings` で、システム設定のその場所が開きます。

アプリで立ち上げた Mac のハブはアプリに含まれるプログラムで、アプリが自分のログイン項目（launchd エージェント）として登録します。そのため、システム設定のログイン項目と権限の一覧に Quilt として表示されます。アプリを更新したり移動したりすると、アプリが次に起動したときに登録し直します。

## Linux デスクトップ

Mac と同じアプリ、同じ画面です。リリースには 2 つの形式があります。

- **AppImage**：実行権限を与えて（`chmod +x`）開きます。新しいバージョンをアプリ自身が検知し、Install and update のアプリの行の `download and restart` で更新します。
- **.deb**：`sudo apt install ./Quilt_….deb` でインストールします。新しいバージョンは手動でダウンロードしてインストールし直します。

ハブは systemd のユーザーサービスとして動きます。ログアウト後も動かし続けるには、管理者が `sudo loginctl enable-linger <ユーザー>` を実行します。アプリはシステムのパッケージを自分ではインストールせず、足りなければ `sudo apt install …` の 1 行を表示します。Linux デスクトップアプリは、コードはそろっていますが、実機でのビルド・実行の確認がまだ残っています。

## Windows

リリースの zip（`quilt-windows-amd64.zip`）を展開し、そのフォルダの PowerShell で次を実行します：

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

ファイルのブロック解除、Claude Code と Tailscale の確認、`hub init`（ログイン時に自分のアカウントで起動するタスクスケジューラのタスク。管理者権限は不要）を行い、`-Device` で名前を指定した側の接続コードを表示します。Windows のハブはアプリのないハブなので、そのコードは Mac のコンソールの `Connect a hub`（`This device › Setup` の 4 つ目のステップ）の接続画面の一番下の折りたたまれた欄 `a hub without the app (a server, a Windows hub)` に貼り付けます（[ハンドオフとハブの接続](handoffs.md)）。

## Linux サーバー

```bash
tar xzf quilt-linux-amd64.tar.gz && quilt-linux-amd64/bin/hub init
```

ハブは systemd のユーザーサービスとして動きます。最初のノードは `hubctl piece add <名前> --folder <フォルダ>` で作成します。アプリの確認画面が行うことを、シェルでは引数で指定します。

```bash
hub init --plan          # 何を変更し何を残すか、リードの候補とログイン状態。何も変更しません
hub init --lead codex    # リードを指定して立ち上げます：auto（既定）、claude、codex、antigravity、none
hub init --listen none   # ほかのデバイスを受け入れません
```

## サーバーを表示のみのコンピューターに

ハブを立ち上げずに環境だけを送らせる Linux サーバーには、`quilt-piece` ひとつだけをインストールします。ハブのノード追加で `別のコンピューター` › `向こう側から接続` › `表示のみ` を選ぶと、サーバーに貼り付ける 1 行が表示されます（[ノード](pieces.md)）。

## OS ごとに使える機能

| 機能 | Mac | Linux | Windows |
|---|---|---|---|
| 初回インストール | アプリ、または `hub init` | デスクトップはアプリ、サーバーは `hub init` | `install.ps1` |
| ハブをサービスとして | アプリのログイン項目（launchd）。`hub init` で立ち上げると launchd サービス | systemd ユーザーサービス | タスクスケジューラ（管理者権限不要） |
| シェルセッション | tmux | tmux | Git Bash があれば bash、なければ PowerShell |
| アプリ内のターミナル（閉じても動く） | 対応 | ビルドに含まれる、確認前 | なし |
| コンテナのノード | Docker Desktop | Docker | Docker Desktop（WSL2）、確認前 |
| VM のノード | QEMU + HVF | QEMU + KVM | なし |
| 表示のみのコンピューター（サーバー側） | なし | 対応 | なし |
| コンソールアプリ | 対応（公証済み） | AppImage・.deb、確認前 | コードのみ、確認前 |

対応していない機能は、使おうとすると「このプラットフォームではまだ使えない」というエラーになります。

Windows のノードでフローのコマンドステップを実行するには Git Bash が必要です。Git Bash がないか `QUILT_WINDOWS_SHELL=powershell` を設定している場合、そのステップは理由を示して止まります。

## 更新

同じインストールをもう一度行うと更新になります。Mac のコンソールは、ハブがアプリの持っているものより古ければ、Summary に `update the hub` の 1 行を表示します。押すと、`This device › Install and update` の一番上にある Update the hub のボックスが、押す前に次を示します：

- **変わるもの**：バイナリのバージョン、承認ルールの mod、イメージの素材、再起動。
- **そのまま残るもの**：設定、承認ルール、トークンとハブのキー、デバイス・状態・記録、ノード。

更新では、バイナリを置き換える前に、設定・トークン・キー・状態と以前のバイナリを `~/.quilt/backups/<時刻>-<以前のバージョン>` にコピーし（直近 3 つを保持）、終わると設定・承認ルール・トークン・キーがそのままかを照合して報告します。シェルでは `hub init --plan` が同じ内容を示します。このマシンのほかのハブのうち動いていたものも、同じバイナリで再起動します。開いているターミナルは、更新しても切断されません。

### 変わったこととやること

リリースごとに変更記録があります。新しいこと、変わったこと、直したこと、そして更新後にやること。更新する前に、`This device › Install and update` の新しいリリースのカードがその三行、やること（必ずやるものが先）、`Full change record` を表示します。変更記録ができる前のリリースは、これまでどおりノートだけです。

更新後、ハブが新しいリリースで初めて起動すると、Inbox にお知らせを一つ残します: `Quilt was updated: what changed and what to do`。リリースを飛ばした場合（1.0.0-beta.14 から 17）は、一つのお知らせにリリースごとの節としてまとまります（[Inbox](inbox.md)）。

スマートフォンのアプリがハブより古いと、スマートフォンの上部バーの下に一行（`Hub 1.0.0-beta.17: update this app to use what is new`）が出て、Mac の `<appliqué> settings › Incoming: connected here` のそのスマートフォンの行も同じことを言います。つながったハブが古いリリースなら、そのカードに同じ一行が出ます。更新後に初めてつながるエージェントは、変わったツールを一度だけ知らされ、記録は `hub_docs` で読みます。

## ロールバック

```bash
hub rollback            # 直近のバックアップのバイナリに戻す
hub rollback --files    # 設定・トークン・キー・状態もそのバックアップに戻す
hub rollback --list     # バックアップの一覧
```

`--files` なしでロールバックすると、更新後に変更した設定は残ります。設定をひとつだけ以前に戻すには、`<appliqué> settings › Backup and moving` でそのバージョンを復元します。

更新のバックアップには `quilt.db` のコピーも入ります。`hub rollback --files` は今の `quilt.db` を削除せず `replaced/<時刻>/` に移してから、バックアップのものを戻します。記録を `quilt.db` に移したリリース（2026-12-15）は、最初の起動時に以前のファイル（`transcript.jsonl`・`terminals.json`・`state.json`）を一度取り込み、そのリリースの間は以前のファイルにも書き続けます。そのため前のリリースに戻しても、その間の記録・メール・状態はそのまま見えます。もう一度このリリースに上げると、前のリリースがその間に書いた記録・メール・状態も `quilt.db` に取り込みます。

## ハブのホームフォルダ

ハブが使うものはすべて `~/.quilt`（Windows では `%USERPROFILE%\.quilt`）にあります。1 台のマシンに追加で作ったハブは、`~/.quilt/appliques/<名前>/` に同じ構成で置かれます。このフォルダのファイルは手で編集せず、アプリの Settings か `hubctl` で変更します。

| 場所 | 内容 |
|---|---|
| `hub.json` | ハブ・エージェント・ノード・ジョブの設定 |
| `policy.json` | 承認ルール |
| `operator.token` | 人（運用者）のトークン。このマシンの外には出ません |
| `quilt.db` | 記録・ターミナルのメール・ハブの状態（2026-12-15 のリリースから）。記録が 200MB を超えると、古いものは隣の `quilt-archive-<日付>.db` に移され、削除はされません。サイズは `<appliqué> settings › Storage` で見ます |
| `history/`、`backups/` | 設定の以前のバージョン、更新前のバックアップ |
| `lead/work/` | デフォルトエージェントが作業するフォルダ |
