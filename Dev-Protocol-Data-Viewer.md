# Overview
https://explorer.graphql.devprtcl.com
to retrieve data for Dev Protocol events and variables using GraphQL.

# query
## First things first
See the SQL file of [Table Creation SQL List](https://github.com/dev-protocol/event-saver/tree/main/local_test/db/docker/db/init) for a description of the tables and columns available for the query.

You can only execute queries that refer to data, not register or update it.


# Tips

## command execution
The query can be executed as a command as well as on the screen.

example
```
curl -X POST -H "Content-Type: application/json" --data '{ "query": "{ Properties { property_meta(limit: 10) { property author} }" }' https://api.devprtcl.com/v1/graphql
```

## Number of records.
The maximum number of records that can be retrieved at any one time is 100.
If you want to retrieve more than 100 records, use pagination or other methods to execute the API multiple times.

## Using Apollo command to get schema information
Please refer to [Exporting the Hasura GraphQL schema(Using Apollo CLI)](https://hasura.io/docs/1.0/graphql/manual/schema/export-graphql-schema.html#using-apollo-cli) to get it.

You don't need to specify a header for the endpoint.