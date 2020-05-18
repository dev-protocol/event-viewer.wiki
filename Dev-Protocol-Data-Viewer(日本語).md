# 概要
https://graphql-explorer.now.sh/
にアクセスすると Dev Protocolのイベントや変数のデータをGraphQLを使って取得することができます。

# クエリ
## はじめに
利用することができるテーブル名、カラム名は[[テーブル・カラム情報|https://github.com/dev-protocol/event-viewer/wiki/%E3%81%9D%E3%81%AE%E4%BB%96Tips#%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%82%AB%E3%83%A9%E3%83%A0%E6%83%85%E5%A0%B1]]をご覧ください。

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




