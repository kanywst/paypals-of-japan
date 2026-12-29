# 開発と調査

[English](development.md)

## 送信前の確認

CI と同じ確認を手元で実行します。

```sh
npm test
npm run validate
npm run check
npm run build
```

E2E は、ビルドのあとでプレビューサーバーを起動し、別のターミナルから実行します。

```sh
npm run preview -- --port 4323
npm run e2e
```

プレビューは `/paypals-of-japan/` 以下で配信され、E2E スクリプトもこのパスを使います。

## データと画像

- `src/data/families.json`: 出身企業の名前、設立日、出典
- `src/data/members.json`: 人物、前職、創業した会社、人物ごとの出典
- `src/data/families-meta.json`: 出身企業の表示名、グラフ用の略号、色
- `src/data/logos.json`: ロゴの一覧。画像は `public/logos/` にあります
- `public/logo.svg`: サイトのロゴ。`public/favicon.svg` は小さいサイズ用に簡略化したもの、`public/apple-touch-icon.png` はホーム画面のアイコンです
- `src/lib/data.ts`: 型付きのデータ処理と、出身企業・年表・系図の組み立て
- `src/i18n.ts`: 英語と日本語の共通ラベルとルート

データやロゴを変更したら `npm run validate` を実行してください。必須項目、ID、参照、出典、日付、ステータス、ロゴファイルを検査します。英語名と日本語名はそろえ、名前を直す場合も既存の ID は変えません。データ処理や操作を変更したらテストも追加・更新してください。

会社数は、英語名から生成した会社 ID ごとに数えます。

## 毎週の出典調査

GitHub Actions の Source review は、毎週月曜の日本時間 6 時 23 分に実行されます。手動でも起動できます。出典の取得結果と、空白や表記を正規化した引用の一致状況を調べ、取得できない URL があるとジョブが失敗します。取得制限やページの変更でも不一致になるため、データを直すかどうかは原文と照らし合わせて判断してください。

`EDINET_API_KEY` が設定されている場合は、直近 8 日分の有価証券報告書から追加候補を抽出し、概要欄に表示します。公開データには、出典を確認してから反映します。

手元で使うスクリプトは次のとおりです。

- `node scripts/audit-sources.mjs`: 出典別の結果を `.cache/sources.json`、人物別の結果を `.cache/careers.json` に出力します。
- `node --import tsx scripts/audit-logos.mjs`: ロゴ一覧と未登録 ID を `.cache/` に出力します。
- `node scripts/audit-ui.mjs`: 起動中のプレビューから、日英の画面と計測結果を `.cache/screens/` に保存します。既定の URL は `http://localhost:4323/paypals-of-japan` で、環境変数 `B` で変更できます。

これまでの確認結果は [source-review.md](source-review.md) にあります。
