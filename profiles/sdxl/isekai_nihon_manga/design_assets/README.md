# 異世界ニホン デザイン資産

2026-12-24に確定した個人通信板の正本デザイン画と「異世界ニホン通信」ロゴは、
GitHub Releaseのアセットとして保管し、PNG本体とZIPはGitツリーには含めない。

## 正本ZIP

| 項目 | 値 |
|---|---|
| Release | [異世界ニホン デザイン資産 v1](https://github.com/popchami/comfyui-mobile-system/releases/tag/isekai-nihon-design-assets-v1) |
| Releaseタグ | `isekai-nihon-design-assets-v1` |
| ファイル名 | `isekai_nihon_design_assets_v1.zip` |
| ダウンロード | https://github.com/popchami/comfyui-mobile-system/releases/download/isekai-nihon-design-assets-v1/isekai_nihon_design_assets_v1.zip |
| SHA-256 | `4ef01a50dd96e4ec5d5f57626793238cdf2982da0b11468124c2184843ef8b0c` |
| 容量 | 2,365,692 bytes |
| ZIP内部ルート | `isekai_nihon_design_assets_v1` |

取得元・容量・SHA-256・収録画像の機械可読な記録は `packages.json` を参照。

## 収録ファイル

- `personal_communication_slate_design_v1.png`
  - 個人通信板の正本デザイン画（正面・側面・裏面、2320×1088）
- `isekai_nihon_tsushin_logo_v1.png`
  - 「異世界ニホン通信」ロゴ（1536×512）
- `manifest.json`
  - 画像寸法・容量・SHA-256
- `SHA256SUMS.txt`
  - PNGと `manifest.json` のSHA-256
- `README.md`
  - 固定仕様と使用方法

## 個人通信板の固定仕様

- 木枠＋羊皮紙色画面
- 上部中央に丸い青い魔導石
- 画面には見出し帯・文字の行・アイコン・掲示カードなどの表示内容を描く
- 鏡のように反射させない
- 裏面は木目＋同心円彫刻、四隅に真鍮リベット

マンガやロゴを生成する際は、このデザイン画を参照画像として渡し、形を統一すること。
表紙には同じロゴを合成して統一感を出すこと。
