# 暗算 (PWA)

ブラウザで動く暗算トレーニング。インストール可・オフライン対応・記録は端末内 (IndexedDB / localStorage) に保存。

## 中身

```
docs/
├── index.html            アプリ本体（HTML/CSS/JS 一体）
├── manifest.webmanifest  PWA マニフェスト
├── sw.js                 Service Worker（オフライン用キャッシュ）
├── icons/                アイコン (192 / 512 / maskable)
└── .nojekyll             GitHub Pages の Jekyll 処理を無効化
```

## GitHub Pages で公開する

1. このリポジトリを GitHub に push
2. **Settings → Pages** を開く
3. **Build and deployment → Source** を「Deploy from a branch」にする
4. Branch を `main`、フォルダを **`/docs`** に設定して Save
5. 数十秒後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

公開後、スマホのブラウザで開くと「ホーム画面に追加」でインストールできます。

## 更新したとき

`index.html` などを変更したら、`sw.js` の `CACHE` のバージョン文字列を上げる（例: `anzan-v1` → `anzan-v2`）。
古いキャッシュが破棄され、新しい内容が配信されます。

## ローカル確認

```sh
cd docs
python3 -m http.server 8777
# http://localhost:8777 を開く
```
