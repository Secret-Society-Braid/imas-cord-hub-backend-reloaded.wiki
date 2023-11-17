# Version型情報

## 忙しい人のための型スキーマ

`TypeScript`での型定義は以下のようになります。

```typescript

{
  codebase: {
    major: number,
    minor: number,
    patch: number
  },
  data: {
    revision: string,
    count: {
      servers: number,
      fansites: number
    }
  }
}

```

他言語についても、上記の型スキーマを参考にしてください。

## 各種フィールド情報

### codebase

APIを構成しているソフトウェアソースのバージョン情報です。

#### major

- 型: `number`
- 説明：ソフトウェアソースのメジャーバージョンです。

#### minor

- 型: `number`
- 説明：ソフトウェアソースのマイナーバージョンです。

#### patch

- 型: `number`
- 説明：ソフトウェアソースのパッチバージョンです。

### data

APIが提供しているデータのバージョン情報です。情報提供がある都度、不定期で更新されます。

#### revision

- 型: `string`
- 説明：データ全体のリビジョンです。この値はデータの種類に関わらず更新がある都度更新されます。

#### count

##### servers

- 型: `number`
- 説明：現在登録されているサーバーの数です。

##### fansites

- 型: `number`
- 説明：現在登録されているファンサイトの数です。

## 関連リソース

- [[wikiホーム|Home]]
- [[サーバー型情報|serverType]]
- [[ファンサイト型情報|fansiteType]]
