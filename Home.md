# `ImasCordHub API` へようこそ！

ここからAPIの各エンドポイントの仕様、説明などをご覧いただけます。コードそのものの疑問点は [こちら](https://github.com/Secret-Society-Braid/imas-cord-hub-backend-reloaded/discussions/new/choose) より直接新規Discussionsスレッドを建ててください。

## アクセス可能なエンドポイント

注：明記しない場合はすべて `GET` メソッドのみ受け付けます。将来的に、`GET` 以外のリクエストに対しては `405 Method Not Allowed` ステータスコードを返します。

- [[/servers|servers]]
- [[/fansites|fansites]]
- [[/version|version]]
- [[/health|health]]
- [[/(ルート)|root]]

## データ型情報

エラーステータスを除く全てのエンドポイントで `application/json` 形式で返却されます。

- [[Server型|types/serverType]]
- [[Fansite型|fansiteType]]
- [[Version型|versionMap]]
- [[Health型|healthMap]]

`Server型` もしくは `Fansite型` の場合、配列で返却される場合とオブジェクト一つのみが返却される場合とがあります。詳細は上記のエンドポイントの説明にてご確認ください。

## その他、APIに関連する事柄について

### APIへの新規情報追加、削除、変更について

[こちらのピン止めDiscussion]() をご覧ください。

### 想定外のAPI戻り値やエラーステータスについて

[こちらのピン止めDiscussion]() をご覧いただくか、[こちら](https://github.com/Secret-Society-Braid/imas-cord-hub-backend-reloaded/issues/new/choose) より新規Issueを建ててください。

### その他、APIに関する問い合わせ

[こちら](https://github.com/Secret-Society-Braid/imas-cord-hub-backend-reloaded/discussions/new/choose) からDiscussionスレッドを開始してください。

## APIデータのライセンスに関する情報

![CC BY-NC-SA 4.0](https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1)![CC BY-NC-SA 4.0](https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1)![CC BY-NC-SA 4.0](https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1)![CC BY-NC-SA 4.0](https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1)

このAPIを通して提供されるデータは [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) ライセンスの下、公開されています。

さらなる情報は [CC BY-NC-SA 4.0 Legal Code](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode) をご確認ください。

このライセンス情報は提供データにのみ有効であり、APIコードベースには適用されません。
