# Overview
https://graphql-explorer.now.sh/
to retrieve data for Dev Protocol events and variables using GraphQL.

# query
## First things first
1. table name, column name
See the SQL file in [Table Creation SQL List](https://github.com/dev-protocol/event-viewer/tree/master/local_test/db/docker/db/init) for the names of the tables and columns that can be used in the query.

Tables and columns are also described in the SQL file.

Note that system.sql is a query for the system, so please ignore it.

Alternatively, you can click on the "Docs" link at the top right of the screen to view it.

Translated with www.DeepL.com/Translator (free version)

2. query
Only queries that can refer to data can be executed, and cannot be registered or updated.

## Basic form

You can specify a table name and the column name associated with it as follows
In the following case, the allocator_before_allocation table's blocks, mint, token_value, market_value, assets, and total_assets columns are retrieved.
``''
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
``''

If you add "_by_pk" after the table name, you can search by primary key.

``''
{
  allocator_allocation_result_by_pk(event_id: "test-id") {
    result
  }
}
``''

## Multiple data

Data from multiple tables can be retrieved at one time.

``''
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
``''

You can also use relationships to retrieve data.

``''
query MyQuery {
  allocator_allocation_result {
    property_creation {
      block_number
      event_id
      from_address
    }
  }
}
``''

See DOCS for information on relationships.

## reserved word

### Basic
You can use the reserved words distinct_on, limit, order_by, where, and offset.
The basic usage is the same as SQL.
Please check the Docs on the screen or [Sort query results](https://hasura.io/docs/1.0/graphql/manual/queries/sorting.html) for the words that can be specified in order by.
　
``''
{
  allocator_allocation_result(distinct_on: market, limit: 10, order_by: {market: asc}, where: {block_number: {_eq: 10}}, offset: 10) {
    lockup_value
    market
  }
}
``''

### Aggregation.
You can use the aggregate function by adding "_aggregate" at the end of the table name.

From basic aggregates such as count, avg, min, and sum, standard deviation such as stdev, population variance such as var_pop, and variance functions such as variance can be used.

You can also specify the nodes section to retrieve the value used in the calculation at once.

``''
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
``''

# Other Tips

## command execution
The query can be executed as a command as well as on the screen.

example
``''
curl -X POST -H "Content-Type: application/json" --data '{ "query": "{ reward_calculation_result { allocate_result alocator_allocation_result_event_id block_number holder_reward lockup metrics staking_reward }" }' https://api.devprtcl.com/v1/graphql
``''

## Number of records.
The maximum number of records that can be retrieved at any one time is 100.
If you want to retrieve more than 100 records, use pagination or other methods to execute the API multiple times.

## Using Apollo command to get schema information
Please refer to [Exporting the Hasura GraphQL schema(Using Apollo CLI)](https://hasura.io/docs/1.0/graphql/manual/schema/export-graphql-schema.html#using-apollo-cli) to get it.

You don't need to specify a header for the endpoint.

Translated with www.DeepL.com/Translator (free version)
