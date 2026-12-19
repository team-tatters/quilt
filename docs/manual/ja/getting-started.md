---
title: はじめに
description: Mac に Quilt をインストールし、ハブを立ち上げ、エージェントをつなぎ、最初の仕事を渡して Inbox で承認するまで。
---

# はじめに

この章では Mac を例に、最初から最初の仕事を渡すまでを順に追います。Linux のデスクトップアプリも同じ画面です。Windows PC と画面のない Linux サーバーについては [インストール・更新・ロールバック](install.md) を参照してください。手順は 4 つです：ハブを立ち上げる → エージェントをつなぐ → ノードを追加する → 最初の仕事を渡す。

## 用意するもの

- Apple シリコン搭載の Mac。
- デフォルトエージェントとして使うエージェントひとつのインストールとログイン：Claude Code、Codex、Antigravity のいずれか。
  - Claude Code：`curl -fsSL https://claude.ai/install.sh | bash` でインストールし、`claude auth login` でログインします。
  - Codex：`npm install -g @openai/codex` でインストールし、`codex login` でログインします。
  - Antigravity：`agy` をはじめて実行するときに Google アカウントでログインします。
- スマートフォンや別のマシンとつなぐには Tailscale。
- シェルセッションを使うには tmux、コンテナのノードを使うには Docker Desktop。

エージェントはあとからインストールしてもかまいません。その場合はデフォルトエージェントなしでハブを立ち上げ、あとで選びます。

## 1. アプリを開いてハブを立ち上げる

1. [Quilt.dmg をダウンロード](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)して開き、Quilt をアプリケーションフォルダに移します。CBT の間、公開ダウンロードは Mac アプリです。
2. Quilt を開きます。Mac アプリは Developer ID で署名され Apple の公証を受けているため、macOS はインターネットから入手したアプリを開くかを一度だけ確認します。
3. このマシンにハブがなければ、作業ウィンドウの代わりに**オンボーディングウィンドウ**が開きます。左のレールには Welcome、Setup の 4 つのステップ（Set up the hub、Connect agents、そして `optional` の付いた Add a node と Other devices）、Done が並び、選んだものが右側に表示されます。Welcome の `Start` を押すと Set up the hub に進み、初回インストールの確認画面が表示されます。スマートフォンとブラウザのコンソールにはこのウィンドウがなく、`This device › Install and update` が最初に開きます。

確認画面は、押す前に 4 つの項目を示して選ばせます。一番上の行にあるとおり、`set up the hub` を押すまで何も変更されません。

| 項目 | 選ぶもの |
|---|---|
| **Default agent** | このハブで常に待機して仕事を受けるエージェントひとつ。各行にバージョン、パス、ログイン状態（`logged in`、`not logged in`、`login expired`、`login not known`）があり、ログイン済みのものの中から Claude Code → Codex → Antigravity の順で最初のものが `recommended` として選ばれています。ログインしていない行の `log in` は、その行のすぐ下に Quilt のターミナルパネルを開いて、そのエージェントのログインコマンドを実行します。`hide terminal` で畳んでもログインは続き、終わると自動でもう一度確認します。Antigravity は初回起動がログインなので抜けるまで終わりません。そのときに `check again` を押します |
| **Other devices** | `Let other devices in`。オンにすると、ハブはこのマシンの Tailscale アドレスでスマートフォンやほかのハブを受け入れます。Tailscale がなければ、このマシンのプライベートネットワークのアドレスを警告とともに提案します([スマートフォンとデバイス](phone.md)) |
| **Runs in the background** | `Keep the hub running`。Quilt のウインドウを閉じても、エージェントと接続は続きます。Mac ではアプリに含まれるハブをアプリが自分のログイン項目として登録するため、システム設定のログイン項目に Quilt として表示されます。現在のバージョンでは常にオンです |
| **What the default agent may do** | 選んだデフォルトエージェントが尋ねずに何をするかと、最初に使われる承認ルール。新しいハブでは、デフォルトエージェント自身のツール呼び出しも承認ルールで判定します（[承認ルール](gate-policy.md)） |

選んだら `set up the hub` を押します。ステップが順に表示され（このマシンの確認、ハブのインストール、承認ルールの書き込み、デフォルトエージェントの起動、ほかのデバイスの受け入れ、バックグラウンドサービスの登録、ハブの応答確認。ほかのデバイスを受け入れないことにした場合はそのステップがなくなり 6 つ）、終わると「The hub is running on …」の画面になります。画面を離れても立ち上げは続きます。

**ハブが応答するまで：Hub on this Mac。** Mac でこのマシンのハブが応答しないと、Set up the hub のステーションが `Hub on this Mac` カードになり、後ろの 3 つのステーションとウィンドウ下の `Next` がロックされます（その左に理由が一文）。人に尋ねる前に Quilt がまず 2 回まで自分で直し、していることを一行ずつ表示します：サービスの状態を読み直す、残っている古いハブと古いサービスファイルを片付ける（ファイルは `~/.quilt/service-backup/` に移すだけで削除しません）、登録し直して待つ、ハブのログの末尾から既知の失敗（ポート使用中、ホームフォルダの権限、版の不一致）を探して直す。ハブが応答すれば、何も押さずに Connect agents へ進みます。それでもだめなときだけ、することがひとつ表示されます。

- ログイン項目で Quilt がオフ：オンにする場所を描いた図と `Open System Settings`。オンにして戻ると、Quilt が気づいて先へ進みます。
- macOS が登録を拒否：macOS の理由が一行と `Try again`。macOS の原文は `the hub's words` に畳まれます。
- ハブが応答しない：診断が一行と `Try again`、`Copy diagnostics`。コピーされる内容（版、macOS の版、サービスの状態、自動再試行の記録、ログ末尾 50 行、ホームフォルダは `~`）をコピーする前に表示します。

カードの下で権限は 2 つの欄に分かれます。**Needed now** は Run in the background（ログイン項目）ひとつだけで、**When you turn a feature on** の通知・ローカルネットワークなどの権限は、その機能をオンにするときに尋ねます。

![初回インストールの最後の画面：ハブが動いており、デフォルトエージェント、ほかのデバイス、バックグラウンドサービス、承認ルールがそれぞれ 1 行で示され、その下に Connect agents があります。マシン名は伏せてあります。](/captures/guide/install.webp)

ログイン済みのエージェントがひとつもなければ、`set up the hub` が無効になり、`set up without a default agent` が表示されます。これで立ち上げ、デフォルトエージェントはあとで `<appliqué> settings › Default agent` で選びます。最後の画面のデフォルトエージェントの行にも、`no lead agent — choose one in` に続いてそのセクションへのリンクがあります。ステップが失敗すると、その行に理由と `try again`、`show the log` が表示されます。

**デフォルトエージェントなしで立ち上げたハブは、まだ終わっていません。** Setup の最初のステップ Set up the hub が `needs attention` になり、その行にエージェントごとにすることが表示されます。ログインしていないエージェントには `Log in`、ログイン済みのエージェントには `Make it the default agent`（Default agent セクションに移ります）です。Overview の最初の手順にも同じ行が表示されます。オンボーディングウィンドウはこのハブについてもう一度開き（そのハブで `Later` か Done を押すまで）、デフォルトエージェントなしで Done に来ると、Done の代わりにこの最初のステップに戻ります。

**オンボーディングウィンドウの Later と Done。** 左下の `Later` はウィンドウを閉じ、止めたステップと手順を残します。作業ウィンドウの Overview の Setup カードと `This device › Setup` が、そこから `Continue` で続けます。右側の `Back` と `Next: <next station>`（始めていない optional のステップでは `Skip`）でレールを行き来し、Done の `Open Quilt` が作業ウィンドウの Overview を開きます。ステップのページはタイトルをウィンドウの上部に一度だけ表示し、その下の行は状態（`done`、`needs attention`、`not yet`）と理由、そして `Start` か `Open` です。このマシンにハブがない間は、アプリを開くたびにオンボーディングウィンドウが開き、Overview の This machine has no hub yet の行にある `Set up the hub` もこのウィンドウをもう一度開きます。

## 2. ターミナルのエージェントをつなぐ：Connect agents

最後の画面の下にある `Connect agents` がウィザードを開きます。ふだんターミナルで使っている Claude Code と Codex をこのハブにつなぎ、デフォルトエージェントとノードごとに役割と指示を与えます。ステップは Find → Choose → Changes → Check です。

- **Find** で、つなぐエージェントを選びます。Claude Desktop も一覧に表示されます。
- **Choose** で役割を選ぶと、横の Instructions カードに指示の下書きが書き込まれます。編集した文章がそのまま使われます。
- **Changes** は、変更されるファイルの diff と変更される設定を `Setting · Now · After` の表で示します。
- **Check** で適用した結果を確認し、気に入らなければ `Undo` で元に戻します。

`later` を押すとハブの Overview に移ります。同じウィザードは `<appliqué> settings › Roles and instructions` とコマンドパレット（⌘K）に残ります。ターミナルでは `hubctl mcp install` が同じ接続を行います（[ターミナル](terminals.md)）。

## 3. ノードを追加する

エージェントが働く場所を追加します。最初はプロジェクトのフォルダひとつで十分です。

1. サイドバーの Nodes の行の `+` を押します。コマンドパレット（⌘K）の `Add a node`、`This device › Setup` の Add a node のステップも同じパネルを開きます。
2. 種類で **Local folder** を選びます。
3. フォルダ欄の前の `choose…` で、ハブが表示するフォルダツリーからプロジェクトのフォルダを選びます。
4. agents 欄で、そのノードで働くエージェントを選んで作成します。

フォルダに `CLAUDE.md` や `AGENTS.md` があると、Overview にそのファイルをハブの指示として取り込むかどうかを尋ねる行が表示されます（`accept`、`Edit instructions`、`dismiss`）。ほかの種類のノードについては [ノード](pieces.md) にあります。

## 4. 最初の仕事を渡して承認する

仕事はターミナルのエージェントに渡します。デフォルトエージェントはこのハブのセッションと別のハブの間でメッセージを中継する役割なので、デフォルトエージェントの画面の入力は最初はロックされています（下記参照）。

1. サイドバーの Terminals の `+` で新しいターミナルのパネルを開き、プロジェクトのフォルダと Claude Code（または Codex）を選んで `open terminal` を押します。ステップ 2 の Connect agents を済ませていれば、このエージェントはターミナルブリッジでハブにつながります（[ターミナル](terminals.md)）。
2. ターミナルのエージェントに、してほしいことを伝えます。たとえば「dev ノードでテストを実行して、結果を教えて」。エージェントはハブのツールを使って、ノードのセッションに仕事を渡すか、ノードでコマンドを実行します。
3. ノードで読み取り以上のこと（ファイルの書き込み、コマンドの実行）をしようとすると、承認ルールが判定します。`ask` に設定したものは **Inbox** に承認として並びます。サイドバーの Inbox の横に数が付き、通知が表示されます。
4. Inbox でその行を選ぶと、何を（コマンド）、どこで（ノード）、なぜ、が表示されます。`Approve` か `Deny`（メモを添えられます）を押すか、`Later` で保留します。キーボードでは A が承認、D が拒否です。ただし、接続の要求、フローの提案、別のハブから届いた仕事のように、その行のボタンでしか決められない行もあります（[Inbox](inbox.md)）。

![Inbox の承認：ターミナルのエージェントが srv ノードでコマンドを実行しようとしており、Approve、Deny、Later が並びます。](/captures/guide/inbox.webp)

承認したコマンドはちょうど一度だけ実行され、結果は Inbox の **Decided** に、誰が決めたか、何が起きたかとともに残ります。詳しくは [Inbox](inbox.md) を参照してください。

**デフォルトエージェントに直接書くには。** サイドバーのデフォルトエージェント（例：`claude-1`）の画面には、入力欄の場所に「Typing to the default agent is off — give work through a terminal」という 1 行と `Terminals` リンクがあります。それでもデフォルトエージェントに直接書くには、その画面のヘッダー行の右端にある `Type to default agent` をオンにします。オンにした状態はこのデバイスにだけ残ります（[ハブとデフォルトエージェント](appliques.md)）。

## 最初に表示される案内：ガイドカードと Try these first

Overview・Terminals・Inbox に初めて入ると、その画面の上に短いガイドカードが一度だけ表示されます。何なのかと何に使うのかの二文、試すボタン、`Close`、このマニュアルのそのページへのリンクです。Overview ではハブのカードが、それを閉じるとノードのカードが表示されます。ノードのカードの `Make a KB folder` は Documents の新しいコレクションのフォームを、`Make an artifact folder` は Artifact host を選んだ Add a node を開きます。どちらも名前と場所を先に尋ね、押した瞬間には何も作りません。閉じたカードはこのデバイスでは再表示されず、設定の外観（Appearance）ページにある `guide cards` 行の `Show them again` で元に戻せます。

Overview の Needs you の下には **Try these first** カードが 3 つを勧めます：ターミナルをひとつ開く、KB またはアーティファクトのノードをひとつ作る、Inbox に試しの質問をひとつ送る（デフォルトエージェントが短い質問をひとつ送ります）。ボタンは押したときに一度だけ動き、ハブにすでにあるものは自動でチェックされます。3 つすべて済むか `Hide` を押すと消えます。まだ空のノード・Terminals・Inbox の画面には、その画面の用途が一文とマニュアルへのリンクがあります。

## どこまで進んだかを見る：This device › Setup

**This device › Setup** は、上の 4 つのステップ（Set up the hub、Connect agents、Add a node、Other devices & hubs）をひとつの画面に表示します。ステップごとに `done`、`needs attention`（理由を 1 行）、`not yet` が付き、`Open` や `Start` で止まったところから続けられます。ハブの Overview の Setup カードも同じ内容を 1 行で示し、4 つすべて終わると消えます。

デスクトップアプリでは、サイドバー最下部の `Settings` ボタンは、4 つのステップのうちひとつでも残っていればこの Setup のページを、すべて終わっていれば設定ウィンドウで最後に見たページを開きます。アプリメニューの `Settings…`（⌘,、Windows・Linux では Ctrl+,）も同じです。

4 つのステップの下には **Skills and plugins** の行が別にあります。Quilt を使うのに必須のことではないのでステップには数えず、`Open` でこのマシンのエージェントがインストールしたプラグインとスキルを開きます（[スキルとプラグイン](skills.md)）。

## 次に読むもの

- スマートフォンで承認するには [スマートフォンとデバイス](phone.md)。
- エージェントが尋ねずにできることを広げたり狭めたりするには [承認ルール](gate-policy.md)。
- アプリ内でターミナルを開いてエージェントを起動するには [ターミナル](terminals.md)。
- 大きな仕事を複数のターミナルに分けるには [作業の分担](work-split.md)。
