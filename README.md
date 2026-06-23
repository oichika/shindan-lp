# 投稿ブロック診断 | 野のか / NONOKA

インスタグラムで「投稿できない」と感じているひとへ向けた、自己診断ツールです。

## ページ構成

| ファイル | 役割 |
|---|---|
| `index.html` | トップページ（診断の入口） |
| `quiz.html` | 5問の診断質問 |
| `result-a.html` | 結果：完璧主義タイプ |
| `result-b.html` | 結果：反応恐怖タイプ |
| `result-c.html` | 結果：比較疲れタイプ |
| `result-d.html` | 結果：自分喪失タイプ |

## GitHub Pages 公開手順

1. このリポジトリを GitHub に push
2. Settings → Pages → Source: `main` ブランチ / `/ (root)` を選択
3. Save → 数分後に `https://[ユーザー名].github.io/[リポジトリ名]/` で公開

## カスタマイズが必要な箇所

各 `result-*.html` の LINE ボタンリンク（`href="#"` になっている箇所）を実際の LINE 登録 URL に変更してください。

```html
<!-- 変更前 -->
<a href="#" class="line-btn">📩 LINEで処方箋を受け取る</a>

<!-- 変更後（例） -->
<a href="https://lin.ee/XXXXXXX" class="line-btn">📩 LINEで処方箋を受け取る</a>
```

---

© 野のか / NONOKA
