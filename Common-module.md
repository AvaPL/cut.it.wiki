Common module aggregates frequently used functionalities, mainly in form of traits.

## Config
Config trait adds the ability to load config of specified type in a class. Config can be loaded from any source supported by [pureconfig](https://pureconfig.github.io/).

## GraphQL
Provides classes with two routes that can be used to build a GraphQL interface:
* /graphql - a route for executing GraphQL queries against provided schema.
* /graphiql - adds a friendly GraphiQL interface that can be used to write queries executed against /graphql endpoint and to read schema documentation.

## Kafka
Provides a class for obtaining Kafka producers and consumers. Uses [Alpakka Kafka](https://doc.akka.io/docs/alpakka-kafka/current/home.html) to represent them as sinks and sources.

## Links
Includes common parts needed for services integration like data model, Kafka topics and Elasticsearch indices.

## Logging
Logging trait adds [scribe](https://github.com/outr/scribe) logging to a class. It has to be mixed in with App because scribe config is global for a particular microservice. Additionally it allows to change logging level dynamically via GraphQL API. Each class that mixes in Logging trait has a server by default that listens on 0.0.0.0:1065/graphql endpoint. Here the logging level can be changed on the service package level and libraries level. For easier query execution there is also 0.0.0.0:1065/graphiql endpoint with user-friendly interface. 

Example mutation that changes service package logging level to debug and libraries level to warn:
```graphql
mutation {
  changeLevels(levelsChangeInput: {service: "debug", libraries: "warn"}) {
    service
    libraries
  }
}
```