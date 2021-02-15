# 概要
https://explorer.graphql.devprtcl.com
にアクセスすると Dev Protocolのイベントや変数のデータをGraphQLを使って取得することができます。

# クエリ
## はじめに

クエリに利用できるテーブル、及カラムの説明は[テーブル作成SQL一覧](https://github.com/dev-protocol/event-saver/tree/main/local_test/db/docker/db/init)のSQLファイルを見てください。

実行できるクエリはデータ参照のみで、登録、及び更新は不可能です。

# Tips

## コマンド実行
クエリを画面だけではなくコマンドで実行することもできます。

例
```
curl -X POST -H "Content-Type: application/json" --data '{ "query": "{ Properties { property_meta(limit: 10) { property author} }" }' https://api.devprtcl.com/v1/graphql
```


## レコード数
一度に取得できるレコード数は最大100件です。
100を超えるレコード数を取得したい場合はページネーションを利用するなどして複数回APIを実行してください。

## Apolloコマンドを使ってスキーマ情報を取得する
[Exporting the Hasura GraphQL schema(Using Apollo CLI)](https://hasura.io/docs/1.0/graphql/manual/schema/export-graphql-schema.html#using-apollo-cli)を参考にして取得してください。

endpointには『 https://api.devprtcl.com/v1/graphql 』と指定してください。headerを指定する必要はありません。