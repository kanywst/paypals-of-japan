# paypals-of-japan

<img src="public/logo.svg" width="220" alt="paypals-of-japan logo: a horned, grinning boss in a black fedora on a red circle">

paypals-of-japan is a bilingual site about founders who left Japanese technology companies and started their own. It shows the people, the companies they founded, and the family trees that connect them. The name refers to the PayPal Mafia; the site is about entrepreneurs.

**Site: <https://kanywst.github.io/paypals-of-japan/>** · [日本語](#paypals-of-japan日本語)

This is an independent dataset, not a complete census. A person is included when a source supports both the earlier job and the founding of a company. Every person page links to its sources and quotes the line that supports the earlier job. [Sources and method](https://kanywst.github.io/paypals-of-japan/about/) has the full rules, and the [comparison page](https://kanywst.github.io/paypals-of-japan/compare/) offers the data as CSV and JSON.

## Corrections

Open an [issue](https://github.com/kanywst/paypals-of-japan/issues/new) with a link to the source, or send a pull request. A new person needs evidence for both the earlier job and the founding or co-founding; official company pages and filings are preferred.

## Local development

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

[docs/development.md](docs/development.md) covers the checks, the data files and the weekly source review.

## License

Code is available under the [MIT License](LICENSE). Company logos belong to their respective owners and are used to identify the companies.

---

## paypals-of-japan（日本語）

日本のテック企業を出て、自分の会社を創業した人たちをたどる日英バイリンガルのサイトです。人物、創業した会社、会社同士のつながりを掲載しています。名前は PayPal Mafia にちなんだもので、扱うのは起業家です。

**サイト: <https://kanywst.github.io/paypals-of-japan/ja/>**

独自に集めたデータで、網羅的な名簿ではありません。前職と創業の両方を根拠ページで確認できた人を掲載しています。各人物ページには出典と、前職を裏付ける箇所の引用を載せています。詳しい基準は[出典と調べ方](https://kanywst.github.io/paypals-of-japan/ja/about/)にあります。データは[比較ページ](https://kanywst.github.io/paypals-of-japan/ja/compare/)から CSV と JSON でダウンロードできます。

### 訂正と追加

根拠ページのリンクを添えて [issue](https://github.com/kanywst/paypals-of-japan/issues/new) を立てるか、プルリクエストを送ってください。人物の追加には、前職と創業・共同創業の両方の根拠が必要です。公式サイトや届出書類を優先します。

### 開発

Node.js 24 と npm を使います。

```sh
npm ci
npm run dev
```

送信前の確認、データファイル、毎週の出典調査については [docs/development.ja.md](docs/development.ja.md) を参照してください。

### ライセンス

コードは [MIT License](LICENSE) です。会社ロゴの権利は各社にあり、会社を識別する目的で掲載しています。
