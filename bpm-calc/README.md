# BPM電卓（PWA）

タップでBPMを測り、ディレイ（ms）・LFO（Hz）・リバーブの目安を出すiPhone向けWebアプリ。

## ファイルの役割（次のアプリもこの4点セットで作れる）

| ファイル | 役割 |
|---|---|
| `index.html` | アプリ本体。見た目（CSS）と動き（JavaScript）が全部入っている |
| `manifest.json` | 「アプリとしての名札」。ホーム画面の名前・アイコン・全画面で開くこと |
| `sw.js` | オフラインでも開けるように、中身をiPhoneに保存しておく係 |
| `icon-*.png` / `apple-touch-icon.png` | ホーム画面のアイコン |

## iPhoneに入れる流れ

1. このフォルダを https のURLで開ける場所に置く（GitHub Pages / Netlify / Cloudflare Pages など）
2. iPhoneのSafariでそのURLを開く
3. 共有ボタン → 「ホーム画面に追加」

中身を直したら、置き場所のファイルを入れ替えるだけで、次に開いたときに新しい版になる。
