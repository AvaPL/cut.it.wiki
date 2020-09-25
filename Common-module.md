Common module aggregates frequently used functionalities, mainly in form of traits.

## Config
Config trait adds the ability to load config of specified type in a class. Config can be loaded from any source supported by [pureconfig](https://pureconfig.github.io/).

## Logging
Logging trait adds [scribe](https://github.com/outr/scribe) logging to a class. It has to be mixed in with App because scribe config is global for a particular microservice. Additionally it allows to change logging level dynamically via REST API. Each class that mixes in Logging trait has a server by default that listens on 0.0.0.0:1065/logging endpoint for POST requests with minimum logging level. For example
```json
POST /logging
{
  "minimumLevel": "warn"
}
```
sets minimum logging level to warn.