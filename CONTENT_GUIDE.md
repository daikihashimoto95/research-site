# Research Site - MDX Content Guide

## アイコン記法

マークダウン内で絵文字記法を使ってアイコンを表示できます。

### 使用可能なアイコン一覧

#### 一般
- `:person:` - 人物アイコン
- `:memo:` - メモ・鉛筆アイコン
- `:notebook:` - ノートアイコン
- `:books:` - 本アイコン
- `:star:` - 星アイコン
- `:award:` - 賞・トロフィーアイコン
- `:pin:` - ピン・場所アイコン
- `:world:` - 地球・ウェブアイコン
- `:file:` - ファイルアイコン
- `:presentation:` - プレゼンテーションアイコン

#### 連絡先
- `:email:` - メールアイコン
- `:github:` - GitHubアイコン
- `:twitter:` または `:twitter-bird:` - Twitter鳥アイコン
- `:x:` - X (Twitter)アイコン
- `:linkedin:` - LinkedInアイコン
- `:orcid:` - ORCID iDアイコン
- `:building:` - 所属・組織アイコン
- `:school:` - 大学・学校アイコン

#### ステータス
- `:check:` - チェックマーク
- `:x:` - バツマーク
- `:alert:` - 警告アイコン
- `:info:` - 情報アイコン

### 使用例

```markdown
## :person: 橋本大輝

:email: example@university.ac.jp  
:github: [username](https://github.com/username)  
:orcid: [0000-0000-0000-0000](https://orcid.org/0000-0000-0000-0000)

## :memo: 研究紹介

量子多体傷跡状態について研究しています。
```

---

## マークダウンでコンテンツを編集する方法

このサイトではMDX（Markdown + JSX）を使用してコンテンツを管理できます。

### ディレクトリ構造

```
src/
└── content/
    └── pages/          # 全てのページ（About、Research、Papers、Talksなど）
        ├── about.mdx
        ├── research.mdx
        ├── publications.mdx  # 全論文を1つのファイルにまとめる
        └── talks.mdx   # 全トークを1つのファイルにまとめる
```

### 新しいページの作成方法

#### 1. 静的ページを作成する

`src/content/pages/` ディレクトリに `.mdx` ファイルを作成します。

```mdx
---
title: "ページタイトル"
description: "ページの説明"
date: "2025-12-19"
---

# 見出し

ここにコンテンツを書きます。

## サブセクション

- リスト項目1
- リスト項目2
```

アクセスURL: `/page/ファイル名` （例: `about.mdx` → `/page/about`）

#### 2. 論文一覧を編集する

`src/content/pages/publications.mdx` に新しい論文から順に記載します。新しい論文はリストの先頭に追加し、各項目は Markdown の `1.` で始めます。

掲載順はファイルに書いた順です。論文ページでは表示時に件数から降順で番号が付くため、既存の項目の番号を編集する必要はありません。

```mdx
---
title: "出版&nbsp;&nbsp;&nbsp;Publications"
date: "2025-12-19"
---

## 論文&nbsp;&nbsp;&nbsp;Papers

1. **新しい論文のタイトル**\
   著者名\
   Status: Preprint (2026)\
   [[arXiv](https://arxiv.org/abs/xxxx.xxxxx)]

1. **以前の論文のタイトル**\
   著者名\
   Status: Published in 雑誌名 (2025)\
   [[Journal](https://doi.org/xx.xxxx/xxxxx)]
```

開発サーバーを起動すると、`http://localhost:3000/research-site/publications` で表示を確認できます。

#### 3. トーク一覧を編集する

`src/content/pages/talks.mdx` を直接編集します（全トークを1つのファイルにまとめます）。

```mdx
---
title: "Talks & Presentations"
date: "2025-12-19"
---

## Talks

- **トークタイトル1**  
  会議名 • 日付  
  Type: Poster / Talk  
  トークの説明
  {/* [Slides](/files/slides.pdf) */}

- **トークタイトル2**  
  会議名 • 日付  
  Type: Talk  
  説明...
```

アクセスURL: `/talks`

#### 4. CVを編集する

`src/content/pages/cv.mdx` に学歴を記載します。本文は既存ページと同じMDXで管理し、各項目は折り畳まずに表示します。

学歴は `## :school: 学歴&nbsp;&nbsp;&nbsp;Education` の下に、年月・大学・研究科・専攻・課程をリストで追記してください。

職歴・外部資金・受賞を掲載するときは、同じファイルの末尾に必要な見出しとリストを追加します。ページのコードを変更する必要はありません。以下は記載形式の例です。年月や内容は実際の情報に置き換えてください。

```mdx
## :building: 職歴&nbsp;&nbsp;&nbsp;Employment

- **YYYY-MM – 現在　所属機関**\
  職名

## :file: 外部資金&nbsp;&nbsp;&nbsp;Funding

- **YYYY-MM – YYYY-MM　制度名・研究課題名**\
  配分機関・役割・課題番号

## :award: 受賞&nbsp;&nbsp;&nbsp;Awards

- **YYYY-MM　賞の名称**\
  授与機関・対象となった研究や発表
```

アクセスURL: `/cv`（ベースパス込みでは `/research-site/cv`）

### Frontmatterの設定項目

#### 全ページ共通

| 項目 | 必須 | 説明 |
|------|------|------|
| `title` | ✓ | ページタイトル |
| `description` | - | 説明文 |
| `date` | ✓ | 日付（YYYY-MM-DD形式） |

### Markdownの記法

#### 見出し

日本語と英語を併記する見出しと `title` は、間に `&nbsp;&nbsp;&nbsp;` を入れ、前後に通常のスペースを追加しません。

```mdx
title: "経歴&nbsp;&nbsp;&nbsp;CV"

## 学歴&nbsp;&nbsp;&nbsp;Education
```

表示時は共通の `HeadingText` コンポーネントが日英の区切りを読み取り、CSSで間隔を `1rem`（標準16px、`gap-x-4`）に統一します。画面が狭い場合は英語部分を折り返します。JSXで直接記述する日英見出しも `flex flex-wrap items-baseline gap-x-4 gap-y-1` を使用してください。

余白の考え方は、デジタル庁デザインシステムの[余白](https://design.digital.go.jp/dads/foundations/spacing/)と[アクセシビリティ](https://design.digital.go.jp/dads/foundations/spacing/accessibility/)を参考にしています。16pxはこのサイトで採用する間隔です。

```markdown
# H1見出し
## H2見出し
### H3見出し
```

#### テキスト装飾
```markdown
**太字**
*イタリック*
`インラインコード`
```

#### リスト
```markdown
- 順序なしリスト
- 項目2

1. 順序付きリスト
2. 項目2
```

#### リンク
```markdown
[リンクテキスト](https://example.com)
```

#### 引用
```markdown
> 引用文
```

#### コードブロック
````markdown
```python
def hello():
    print("Hello, World!")
```
````

### カスタムコンポーネントの使用

MDXではshadcn/uiのコンポーネントも使用できます。

```mdx
<Card>
  <CardHeader>
    <CardTitle>カードタイトル</CardTitle>
    <CardDescription>カードの説明</CardDescription>
  </CardHeader>
  <CardContent>
    カードの内容
  </CardContent>
</Card>

<Button>ボタン</Button>
```

### ファイルの追加後

1. ファイルを `src/content/pages/` に保存
2. 開発サーバーを再起動: `npm run dev`
3. ブラウザでアクセス

## 使い方まとめ

1. **新しいページを追加**: `src/content/pages/新しいページ.mdx` を作成
2. **論文を追加**するには、`src/content/pages/publications.mdx` のリストの先頭に `1.` で項目を追加
3. **トークを追加**: `src/content/pages/talks.mdx` を編集して項目を追加
4. **CVを編集**: `src/content/pages/cv.mdx` に学歴を追記。職歴・外部資金・受賞は必要になった時点で見出しとリストを追加
5. **フロントマター**: ファイルの先頭に `---` で囲んだメタデータを記述
6. **アクセス**:
   - 一般ページ: `/page/ファイル名`
   - 論文一覧は `/publications`
   - トーク一覧: `/talks`
   - 経歴: `/cv`

### 論文・トークの管理

- **論文**は `src/content/pages/publications.mdx` で管理
- **トーク**: `src/content/pages/talks.mdx` を1つのファイルとして管理
- 各項目はマークダウンのリスト形式で記述
- リンクはMDXコメント `{/* */}` でコメントアウト可能
