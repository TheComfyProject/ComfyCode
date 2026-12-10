<div align="center">

# </> ComfyCode

[English](README.md) · **日本語**

**コードエディタとライブプレビューを、1つのHTMLファイルに。**

複数ファイルのワークスペースでHTML、CSS、JavaScriptを書き、
入力しながらプレビューが更新されるのを見て、最後にすべてを
持ち運べる1つの `.html` ファイルとして書き出せます。アカウント不要、
ビルド不要、サーバー不要。

[![Version](https://img.shields.io/badge/version-v1.0--public-blue)](https://github.com/TheComfyProject/ComfyCode/releases/tag/v1.0-public)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyCode/)

### [オンラインで試す](https://thecomfyproject.github.io/ComfyCode/) &nbsp;·&nbsp; [リリースをダウンロード](https://github.com/TheComfyProject/ComfyCode/releases/latest)

![ComfyCode](docs/screenshots/comfycode.png)

</div>

## 特徴

- **単一ファイル**: エディタ全体が自己完結した1つのHTMLファイル（約212 KB）で、外部リクエストはゼロ。完全オフラインで動きます
- **複数ファイルのワークスペース**: `.html`、`.css`、`.js`、`.json`、`.svg` ファイルをタブとプロジェクトエクスプローラーで並べて編集できます
- **自動バンドル付きライブプレビュー**: ワークスペースのCSSとJSはHTMLプレビューに自動でインライン化され、**Export Single .html** でどこにでも共有できる持ち運び可能な1ファイルを作れます
- **統合コンソール**: プレビューの `console.log` 出力、エラー、警告がコンソールドロワーに表示され、プレビューのコンテキストでJavaScriptを実行できます
- **エディタツール**: シンタックスハイライト、行番号、検索と置換、整形と圧縮、ワンクリックのHTMLスニペット
- **開発者向けユーティリティ**: 差分ビューア、Base64とURLのエンコードとデコード、HEXとRGB変換付きカラーピッカー
- **レイアウトと表示幅**: 横分割、縦分割、エディタのみ、プレビューのみ。プレビュー幅はDesktop / 768px / 375px
- **テーマ**: Comfy Dark、Monokai、Comfy Light
- **自動保存**: ワークスペースはブラウザのローカルストレージに自動保存され、再読み込みで復元されます
- **安全なプレビュー**: プレビューされるコードはサンドボックス化されたiframeで動くので、他人のHTMLを開いても保存済みワークスペースには届きません

## 始め方

### 方法1: オンラインで使う

[ライブデモ](https://thecomfyproject.github.io/ComfyCode/)を開いて書き始めてください。`style.css` と `app.js` ファイルを追加し、HTMLからいつも通り参照すれば、プレビューがバンドルしてくれます。

### 方法2: ダウンロードしてローカルで使う

[最新リリース](https://github.com/TheComfyProject/ComfyCode/releases/latest)から `ComfyCode.html` をダウンロードし、モダンブラウザで開いてください。プレビューを含め、すべてオフラインで動きます。

### アプリの書き出し

**Export Single .html** をクリックすると、CSSとJSをすべてインライン化した自己完結HTMLファイルとしてプロジェクトをダウンロードできます。ComfyCode自体と同じ「one file, anywhere」の形式です。

## 仕組みとプライバシー

ComfyCodeはすべてブラウザ内で動きます。サーバーはなく、何もアップロードされません。ファイルはあなたのデバイスのブラウザのローカルストレージにだけ保存されます。ライブプレビューは同一オリジンアクセスのないサンドボックス化されたiframeで動くので、プレビューされるコードは保存済みワークスペースを読んだり変更したりできません。

## アップデート

起動時にこのリポジトリの `version.json` を確認します。新しいバージョンがあれば、リリースへのリンク付きで通知が表示されます。オフライン時や確認に失敗した場合は、アップデートを確認できない旨が表示されます。どちらの場合もアプリ自体はそのまま使えます。取得するのはバージョンファイルだけで、ユーザーデータは送信されません。

## 既知の制限

- ワークスペースはローカルストレージ（ブラウザにより約5 MB）に保存されるので、小さなプロジェクト向けです。安全のため作業を書き出してください
- ファイルのインポートは最大20ファイル、1ファイル2 MB、合計4 MBまで
- npm、パッケージのインストール、モジュールバンドルはありません。JavaScriptファイルはクラシックスクリプトとしてインライン化されるので、ワークスペースファイル間の `import` と `export` は対応していません
- プレビューはサンドボックス化されているため、プレビューされるコードはプレビュー内で `localStorage` のような同一オリジンAPIを使えません
- 共同編集、アカウント、クラウド同期はありません。ブラウザのサイトデータを消すと保存済みワークスペースも消えます

## ライセンス

MIT。[LICENSE](LICENSE)をご覧ください。
