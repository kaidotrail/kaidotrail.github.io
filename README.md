[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Deployment Status](https://github.com/kaidotrail/kaidotrail.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/kaidotrail/kaidotrail.github.io/actions/workflows/deploy.yml)

# 旧街道足跡マップ

江戸時代の旧街道を歩いた記録や情報を公開するサイトを開発しています。

サイトはこちら: https://kaidotrail.github.io/

[利用規約](https://kaidotrail.github.io/terms.html)
[プライバシーポリシー](https://kaidotrail.github.io/policy.html)

## 開発環境

今の所バニラ HTML & CSS & JS で書いています。
将来何かのジェネレーターやフレームワーク等を導入するかもしれません (選定中)。

タスクランナー・フォーマッターに pnpm と Prettier, リンターに ESLint と textlint を採用しています。

- 依存関係解決: `pnpm i`
- format: `pnpm format`
- lint: `pnpm lint`

最終成果物の HTML と JS は esbuild を使って minify しています。
ローカルでこれを実行するには `pnpm build` を実行し、生成された dist ディレクトリを確認してください。

## クエリーパラメーター仕様

各街道ページは以下のクエリーパラメーターを実装しています。

| クエリー | 値             | default | 説明                          |
| -------- | -------------- | ------- | ----------------------------- |
| landing  | {spots,gpx}    | -       | 初期表示画面の指定            |
| select   | (アイコン種別) | -       | 対象のアイコン種別で絞り込む  |
| lat      | 緯度           | -       | 地図の中心の緯度 (自動更新)   |
| lng      | 経度           | -       | 地図の中心の経度 (自動更新)   |
| z        | ズームレベル   | -       | 地図のズームレベル (自動更新) |

landing 未指定時の初期表示画面は以下のルールで決定します。

1. select パラメーターがある場合 -> spots
2. 検索エンジン等の Bot からのアクセスの場合 -> spots
3. それ以外の場合 -> マップ

アイコン種別一覧:

| アイコン種別 | 説明           |
| ------------ | -------------- |
| honjin       | 本陣           |
| ichirizuka   | 一里塚         |
| kosatsuba    | 高札場         |
| pass         | 峠             |
| watashi      | 渡場           |
| bridge       | 橋             |
| guide        | 案内           |
| building     | 建造物         |
| monument     | モニュメント類 |
| shrine       | 神社           |
| temple       | 寺             |
| camera       | 景勝地         |
| food         | 飲食店         |
| shop         | 商店           |
| sakagura     | 酒蔵           |
| sekisho      | 関所           |
| default      | 未分類         |

## License

[CC BY-SA 4.0](LISENCE)
