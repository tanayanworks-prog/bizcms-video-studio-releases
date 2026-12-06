# BIZCMS 動画工房の更新の置き場

BIZCMS 動画工房の新しいバージョン（exe と latest.yml）を Releases に置きます。
アプリはここを見て、新しいバージョンを知らせます。

# 入れ方（購入者の方へ）

## 要るもの
- Windows のパソコン（64ビット）
- 画面の録画には Microsoft Edge（Windows に最初から入っています）
- 管理者の権限は要りません（自分のユーザーの中に入ります）

## 手順
1. リリースのページ（https://github.com/tanayanworks-prog/bizcms-video-studio-releases/releases/latest ）から、`BIZCMS-VideoStudio-Setup-<バージョン>.exe` をダウンロードします（約184MB）
2. ダウンロードした exe をダブルクリックします
3. 青い画面「Windows によって PC が保護されました」が出たら、**詳細情報** を押します
   - この画面は、アプリにコード署名（作った人を証明する電子署名）が無いために出ます

   ![「詳細情報」を押す](docs/install/smartscreen-1.png)

4. 「アプリ：BIZCMS-VideoStudio-Setup-<バージョン>.exe」と出ていることを確かめて、**実行** を押します（発行元は「不明な発行元」と出ます）

   ![「実行」を押す](docs/install/smartscreen-2.png)

5. 進み具合の小さな窓が出て、終わると BIZCMS 動画工房が自動で開きます
   - デスクトップとスタートメニューに「BIZCMS 動画工房」のショートカットができます
   - 入る場所は `%LOCALAPPDATA%\Programs\bizcms-video-studio\` です

青い画面が出ないときは、そのまま手順5に進みます。

## 新しいバージョンが出たとき
- アプリを開いて20秒後と、6時間ごとに新しいバージョンを確かめます
- 見つかると、画面の上の帯に「新しい版」が出ます。押すと変わったことが出るので、**入れて開き直す** を押します
- 入れ替えが済むと、自動で開き直します。素材・設定・しまった APIキーは消えません

## 消し方
- Windows の設定 ▶ アプリ ▶ インストールされているアプリ ▶ 「BIZCMS 動画工房」の「…」▶ アンインストール
- 設定（`%APPDATA%\BIZCMS 動画工房\settings.json`）と、資格情報マネージャーにしまった APIキーは残ります。要らなければ、設定の各カードの「しまった鍵を消す」を先に押してから消してください

# 使っているソフトウェア（FFmpeg）
BIZCMS 動画工房は、動画のビルドに FFmpeg（https://ffmpeg.org ）を使っています。FFmpeg は LGPL バージョン3 で配られています。BIZCMS 動画工房の作者が作ったものではありません。同梱の FFmpeg は、変えずにそのまま入れています。
- 使用許諾の本文・ビルドの設定・ソース：アプリの設定 ▶「このアプリについて」▶「FFmpeg のフォルダを開く」
- 同じ版のソース：各リリースの `FFmpeg-<コミット>.tar.gz`（0.6.0 は `FFmpeg-8524289d26289716f667e3386378a02c69272332.tar.gz`）
- 利用規約（第15条）：https://tanayanworks.com/terms
