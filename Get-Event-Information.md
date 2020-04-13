# 概要
イベント情報を取得します。

# コマンド例
```
curl -X POST -H "Content-Type: application/json" --data '{ "query": "{ allocator_before_allocation { blocks mint token_value market_value assets total_assets} }" }' https://dev-protocol-event-viewer.azurewebsites.net/events/v1/graphql?code=8pxrHqDXIvcIw9SiFG0ZL/NaW9lznOpf8dAlvkTtyqeY8wXW38ewdg==
```

# クエリ
## 基本形

下記のようにテーブル名とそれに紐づくカラム名を指定することができます。
下記の場合だとallocator_before_allocationテーブルのblocks、mint、token_value、market_value、assets、total_assetsカラムの情報を複数行取得します。
```
    { 
        allocator_before_allocation { 
            blocks 
            mint 
            token_value 
            market_value 
            assets 
            total_assets
        } 
    }
```

## 利用できるテーブル・カラム名

https://github.com/dev-protocol/event-viewer/tree/master/local_test/db/docker/db/init

に存在するSQLファイルを参照してください。
上記がDev-Protocolのイベントが保存されているテーブルとなります。
1_permissions.sqlと2_contract_info.sqlはシステム設定なので無視してください。

### テーブル・カラム説明


## 予約語
ページネーションとか
一度に取得できるレコードは100件だよ

