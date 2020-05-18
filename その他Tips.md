# テーブル・カラム情報
クエリに利用できるテーブル、及カラムの名前は[テーブル作成SQL一覧](https://github.com/dev-protocol/event-viewer/tree/master/local_test/db/docker/db/init)のSQLファイルを見てください。

テーブルやカラムの説明もSQLファイルに記述されています。

なお、system.sqlはシステム用のクエリなので、無視してください。

# コマンド実行
クエリを画面だけではなくコマンドで実行することもできます。

例
```
curl -X POST -H "Content-Type: application/json" --data '{ "query": "{ reward_calculation_result { allocate_result alocator_allocation_result_event_id block_number holder_reward lockup metrics staking_reward } }" }' https://api.devprtcl.com/v1/graphql
```

# レコード数
一度に取得できるレコード数は最大100件です。
100を超えるレコード数を取得したい場合はページネーションを利用するなどして複数回APIを実行してください。

# Apolloコマンドを使ってスキーマ情報を取得する
[Exporting the Hasura GraphQL schema(Using Apollo CLI)](https://hasura.io/docs/1.0/graphql/manual/schema/export-graphql-schema.html#using-apollo-cli)を参考にして取得してください。

endpointには『 https://api.devprtcl.com/v1/graphql 』と指定してください。headerを指定する必要はありません。