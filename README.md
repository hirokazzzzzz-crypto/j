# famisen-join

ファミ戦レンジャーズのRIVALSプライベートサーバーに、視聴者さんがスマホのホーム画面の
アイコンからワンタップで入れるようにするための中継ページ。

## 仕組み

- `index.html` を開くと、`server.json` の `servers` 配列を見て、
  - **1個だけ(urlが入っているもの)** → 自動でそこに転送
  - **2個以上** → 「サーバー1」「サーバー2」のようなボタンを並べて選ばせる(押したらそこに転送)
  - **0個(全部urlが空)** → 転送せず `fallback_label` の案内文だけを表示
- iPhone(Safari)・Android(Chrome)ともに、このページを「ホーム画面に追加」すると、
  `icons/apple-touch-icon.png`(iPhone)・`manifest.json`の`icons`(Android)が
  自動でホーム画面のアイコンとして使われる(ファミ戦レンジャーズのロゴ)。
  アイコン自体は1個のままで、中のサーバー数に応じて「即転送」⇔「選択画面」が自動で切り替わる。

## サーバーのリンクを変える・増やすとき

`server.json`の`servers`配列だけを書き換えてpushする(HTMLやJSは触らなくていい)。

```json
{
  "servers": [
    { "label": "サーバー1", "url": "https://www.roblox.com/share?code=...&type=Server" },
    { "label": "サーバー2", "url": "https://www.roblox.com/share?code=...&type=Server" }
  ],
  "fallback_label": "(全サーバーのurlが空の時に表示する案内文)"
}
```

サーバーを1個だけに戻したい時は、配列の要素を1個にするだけでよい(自動転送に戻る)。

## 公開(GitHub Pages)

Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` で有効化。
公開URLは `https://hirokazzzzzz-crypto.github.io/famisen-join/` になる想定。

## 元ネタ

アイコン画像は `roblox-shorts-pipeline` リポジトリの
`_website/famisen/discord/server_icon.png` から作成(2026-12-08)。
