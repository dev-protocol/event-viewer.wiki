# 概要
https://graphql-explorer.now.sh/
にアクセスすると Dev Protocolのイベントや変数のデータをGraphQLを使って取得することができます。

# クエリ
## はじめに
1. テーブル名、カラム名
クエリに利用できるテーブル、及カラムの名前は[テーブル作成SQL一覧](https://github.com/dev-protocol/event-viewer/tree/master/local_test/db/docker/db/init)のSQLファイルを見てください。

テーブルやカラムの説明もSQLファイルに記述されています。

なお、system.sqlはシステム用のクエリなので、無視してください。

もしくは、画面右上の「Docs」リンクをクリックして見ることも可能です。

2. クエリ
実行できるクエリはデータを参照できるもののみで、登録、及び更新は不可能です。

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

テーブル名の後に「_by_pk」をつけると主キーによる検索をすることができます。

```
{
  allocator_allocation_result_by_pk(event_id: "test-id") {
    result
  }
}
```

## 複数データ

複数のテーブルのデータを一度に取得することができます。

```
query MyQuery {
  allocator_allocation_result {
    raw_data
    result
  }
  lockup_lockedup {
    raw_data
    token_value
  }
}
```

また、リレーションを利用してデータを取得することができます。

```
query MyQuery {
  allocator_allocation_result {
    property_creation {
      block_number
      event_id
      from_address
    }
  }
}
```

リレーションに関してはDOCSを参照してください。

## 予約語

### 基本
distinct_on、limit、order_by、where、offsetの予約語を利用することができます。
基本的な使い方はSQLと同じです。
order by に指定できる語句は画面上のDocsか[Sort query results](https://hasura.io/docs/1.0/graphql/manual/queries/sorting.html)をご確認ください。
　
```
{
  allocator_allocation_result(distinct_on: market, limit: 10, order_by: {market: asc}, where: {block_number: {_eq: 10}}, offset: 10) {
    lockup_value
    market
  }
}
```

### 集計
テーブル名の最後に「_aggregate」とつけると集計関数を利用することができます。

count、avg、min、sumなどの基本的な集計からstddevなどの標準偏差、var_popなどの母集団分散、varianceなどの分散関数を利用できます。

またnodesセクションを指定すれば、計算に利用した値も一度に取得することができます。

```
{
  allocator_allocation_result_aggregate {
    aggregate {
      count
      avg {
        result
      }
      max {
        result
      }
      min {
        result
      }
      stddev {
        result
      }
      stddev_pop {
        result
      }
      stddev_samp {
        result
      }
      sum {
        result
      }
      var_pop {
        result
      }
      var_samp {
        result
      }
      variance {
        result
      }
    }
    nodes {
      result
    }
  }
}
```

# その他Tips

## コマンド実行
クエリを画面だけではなくコマンドで実行することもできます。

例
```
curl -X POST -H "Content-Type: application/json" --data '{ "query": "{ reward_calculation_result { allocate_result alocator_allocation_result_event_id block_number holder_reward lockup metrics staking_reward } }" }' https://api.devprtcl.com/v1/graphql
```

## レコード数
一度に取得できるレコード数は最大100件です。
100を超えるレコード数を取得したい場合はページネーションを利用するなどして複数回APIを実行してください。

## Apolloコマンドを使ってスキーマ情報を取得する
[Exporting the Hasura GraphQL schema(Using Apollo CLI)](https://hasura.io/docs/1.0/graphql/manual/schema/export-graphql-schema.html#using-apollo-cli)を参考にして取得してください。

endpointには『 https://api.devprtcl.com/v1/graphql 』と指定してください。headerを指定する必要はありません。