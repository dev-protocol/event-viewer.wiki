# テーブル・カラム情報
クエリに利用できるテーブル、及カラムの名前は[テーブル作成SQL一覧](https://github.com/dev-protocol/event-viewer/tree/master/local_test/db/docker/db/init)のSQLファイルを見てください。

テーブルやカラムの説明もSQLファイルに記述されています。

なお、system.sqlはシステム用のクエリなので、無視してください。
# Apolloコマンドを使ってスキーマ情報を取得する
[Exporting the Hasura GraphQL schema(Using Apollo CLI)](https://hasura.io/docs/1.0/graphql/manual/schema/export-graphql-schema.html#using-apollo-cli)を参考にして取得してください。

endpointには『 https://api.devprtcl.com/v1/graphql 』と指定してください。headerを指定する必要はありません。