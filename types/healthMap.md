# health型情報

エンドポイント `/health` にて返却されるAPIの状態情報です。
ステータスコードに加え、以下の情報がJSON形式で返却されます。

```typescript

{
  status: 'ok' | 'maintenance' | 'stop',
  up_since: string
}

```

## 各種フィールド情報

### status

列挙型として3つのうちひとつを返します。`ok` 以外の場合はステータスコード `503` を返します。

### up_since

- 型: string
- 説明： APIコンテナが起動した時間のミリ秒表記です。
