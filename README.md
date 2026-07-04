# MacZip Cleaner

Macで作成されたzipを、Windowsで扱いやすいzipへ作り直すブラウザアプリです。

## できること

- zipファイルをドラッグ＆ドロップ
- Mac特有の不要ファイルを除外
  - `__MACOSX`
  - `.DS_Store`
  - `._filename`
- ファイル名をUnicode NFCへ正規化
- Windows禁止文字を `_` に置換
- Windows予約名を回避
- 同名衝突を `_2`, `_3` で回避
- 修復済みzipをダウンロード
- 変換ログ `maczip-cleaner-log.txt` をzip内に同梱

## 使い方

1. `index.html` をブラウザで開く
2. zipファイルをドラッグ＆ドロップ
3. 変換プレビューを確認
4. 「修復zipを作成」を押す
5. `cleaned_元ファイル名.zip` がダウンロードされる

## GitHub Pagesで公開する方法

1. GitHubで新しいリポジトリを作成
2. `index.html` と `README.md` をアップロード
3. Settings → Pages
4. Branch を `main`、Folder を `/root` にして保存
5. 表示されたURLを開く

## 注意

このアプリはブラウザ内だけで処理します。zipファイルはサーバーへ送信されません。

ただし、zip内のデータ自体が壊れている場合、完全復元はできません。ファイル名整理と、可能な範囲での再zip化を目的にしています。

## ライブラリ

- JSZip 3.10.1
