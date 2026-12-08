# j (旧 famisen-join)

ファミ戦レンジャーズのRIVALSプライベートサーバーに、視聴者さんがスマホのホーム画面の
アイコンからワンタップで入れるようにするための中継ページ。
2026-12-08、リンクを短くするためリポジトリ名を`famisen-join`→`j`に変更
(`https://hirokazzzzzz-crypto.github.io/famisen-join/`→`https://hirokazzzzzz-crypto.github.io/j/`)。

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
    { "label": "プライベートサーバー1", "url": "https://www.roblox.com/share?code=...&type=Server" },
    { "label": "プライベートサーバー2", "url": "https://www.roblox.com/share?code=...&type=Server" }
  ],
  "fallback_label": "(全サーバーのurlが空の時に表示する案内文)"
}
```

サーバーを1個だけに戻したい時は、配列の要素を1個にするだけでよい(自動転送に戻る)。

`kind: "live"`を付けた要素は、通常の丸ボタンの代わりに赤いYouTube風バナーで表示される
(`tag`=小さい上の文字、`label`=太字の見出し、`sub`=小さい下の文字、の3段)。
「次のライブ配信はこちら」のような、サーバー以外へのリンクを目立たせたい時に使う。

```json
{ "label": "次のライブ配信はこちら", "url": "https://www.youtube.com/channel/UCroxqWJ1vsHJBZ-tH_2jC_Q/live",
  "kind": "live", "tag": "プライベートサーバー2は準備中", "sub": "もうコメントできるよ！" }
```

## 公開(GitHub Pages)

Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` で有効化。
公開URLは `https://hirokazzzzzz-crypto.github.io/j/`。

## 元ネタ

アイコン画像は `roblox-shorts-pipeline` リポジトリの
`_website/famisen/discord/server_icon.png` から作成(2026-12-08)。
