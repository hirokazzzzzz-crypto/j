# famisen-join

ファミ戦レンジャーズのRIVALSプライベートサーバーに、視聴者さんがスマホのホーム画面の
アイコンからワンタップで入れるようにするための中継ページ。

## 仕組み

- `index.html` を開くと、`server.json` の `url` に自動で転送される。
- iPhone(Safari)・Android(Chrome)ともに、このページを「ホーム画面に追加」すると、
  `icons/apple-touch-icon.png`(iPhone)・`manifest.json`の`icons`(Android)が
  自動でホーム画面のアイコンとして使われる(ファミ戦レンジャーズのロゴ)。
- `server.json`の`url`が空の間は転送せず、`label`の案内文だけを表示する。

## サーバーのリンクを変えるとき

`server.json`の`url`だけを書き換えてpushする(HTMLやJSは触らなくていい)。

```json
{
  "url": "https://www.roblox.com/games/... (今のプライベートサーバーのリンク)",
  "label": "(url未設定時に表示する案内文)"
}
```

## 公開(GitHub Pages)

Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` で有効化。
公開URLは `https://hirokazzzzzz-crypto.github.io/famisen-join/` になる想定。

## 元ネタ

アイコン画像は `roblox-shorts-pipeline` リポジトリの
`_website/famisen/discord/server_icon.png` から作成(2026-12-08)。
