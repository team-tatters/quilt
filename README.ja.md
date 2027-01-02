# Quilt

言語: [English](README.md) · [한국어](README.ko.md) · **日本語** · [简体中文](README.zh.md) · [Español](README.es.md) · [Français](README.fr.md)

Quilt は、自分のサブスクリプションで使う AI エージェント（Claude Code、Codex、Antigravity）をデバイスごとにひとつのハブにまとめて動かす Mac アプリです。
ハブはエージェントのセッションを起動してセッション間で仕事を受け渡し、エージェントがしてはいけないことは承認ルールが止めるか、先に尋ねます。
人の手が必要なものはすべてひとつの Inbox に集まり、そこで決めます。

![ハブの Overview：あなたを待っているもの、デフォルトエージェントの claude-1 と codex-1、ノードとその状態、最近の作業、ジョブ。](captures/guide/applique.webp)

**[Quilt.dmg をダウンロード](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)**（Apple シリコン）· [マニュアル](https://quilt.tatters.io/ja/docs/) · [はじめに](docs/manual/ja/getting-started.md) · [リリース](https://github.com/team-tatters/quilt/releases)

このリポジトリには、署名・公証済みのアプリのリリース、マニュアル、エージェント向けガイドがあります。ソースは公開していません。

## インストール

1. [最新リリース](https://github.com/team-tatters/quilt/releases/latest)から `Quilt.dmg` をダウンロードします。
2. 開いて Quilt を Applications フォルダに移します。
3. 初めて開いたら、This device › Install and update でこの Mac のハブを立ち上げます。

すべてのリリースは Developer ID Application: Tatters Lab INC. で署名され、Apple の公証を受けています。

## 用意するもの

- Apple シリコンの Mac。
- デフォルトエージェントとして使うエージェントひとつ（Claude Code、Codex、Antigravity のいずれか）のインストールと、自分のサブスクリプションでのログイン。
- スマートフォンや別のマシンとつなぐには Tailscale。
- 必要に応じて：コンテナのノードには Docker Desktop、VM のノードには QEMU、シェルセッションには tmux。

詳しい内容と、ほかの OS に必要なものは[インストール・更新・ロールバック](docs/manual/ja/install.md)にあります。

## 画面を見る

| | |
|---|---|
| ![Inbox の承認：ターミナルのエージェントが srv ノードでコマンドを実行しようとしていて、Approve・Deny・Later があります。](captures/guide/inbox.webp) | ![承認ルール：ルールごとに allow・ask・deny が付いた表と、保存する前に呼び出しを試す欄。](captures/guide/gate.webp) |
| **Inbox。** 承認・質問・自分に渡された仕事を一か所で決めます。 | **承認ルール。** エージェントが尋ねずにしてよいことと、人を待つことを決めます。 |
| ![Flows のキャンバスでローカルのヘルパーモデルが描いた新しいフローの下書き：ask・http・respond のステップと、言われていないので空けた欄の要確認の印。](captures/value/flows.webp) | ![別のハブをつなぐ：誰のマシンか、それぞれが何をできるかを選び、相手側の人が許可するまで何も変わりません。](captures/guide/handoffs.webp) |
| **フロー。** 繰り返す仕事を、ハブが動かすグラフにします。 | **ハブの接続。** 自分の別のマシンや同僚のハブに仕事を渡します。 |

## ドキュメント

- quilt.tatters.io の[マニュアル](https://quilt.tatters.io/ja/docs/)、6 言語。同じページがこのリポジトリの [docs/manual](docs/manual/ja/index.md) にもあります。
- [はじめに](docs/manual/ja/getting-started.md)：ハブの立ち上げから最初の仕事の承認まで。
- [トラブルシューティングとよくある質問](docs/manual/ja/troubleshooting.md)。
- [Quilt for agents](docs/agent/index.md)（英語）：エージェントが Quilt ですることと、使うハブのツール。

## アップデート

アプリは新しいバージョンを自分で確認します。新しいバージョンがあるとサイドバー下の This device に印が付き、This device › Install and update で `download and restart` を押すとダウンロードして再起動します。アプリがより新しいハブを持っているときは、インストールされたアプリが起動時にこのマシンのハブを自分で更新し、結果を Summary に表示します。手動で起動したハブのようにアプリが更新できないときは、Summary に `update the hub` の一行が出て、そこで更新したときにハブが入れ替わります。

## 各リリースのファイル

| ファイル | 用途 |
|---|---|
| `Quilt.dmg` | 初回インストール |
| `Quilt.app.tar.gz`、`Quilt.app.tar.gz.sig` | `download and restart` を押すとアプリがダウンロードするアップデートとその署名 |
| `latest.json` | アプリが問い合わせる最新バージョンの情報 |
| `quilt-pieces-<platform>.tar.gz`、`.minisig` | アプリに入っていない Linux・Windows マシン用のノードのプログラムとその署名 |

## ご意見とセキュリティ

バグや欲しい機能は [issue](https://github.com/team-tatters/quilt/issues/new/choose) でお知らせください。脆弱性は [SECURITY.md](SECURITY.md) に書かれたとおり非公開でお知らせください。

## 利用条件

© Tatters Lab INC. All rights reserved.

Quilt は Claude Code・Codex・Antigravity を各社の規約のもとで動かします。Quilt が守ることと責任の範囲: [各社の規約と免責](https://quilt.tatters.io/ja/docs/vendor-terms/)。
