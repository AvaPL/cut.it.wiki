Link store service has two roles:
* saving cut links to Elasticsearch
* retrieving saved links from Elasticsearch and redirecting the user

![link-store](https://github.com/AvaPL/cut.it/blob/master/wiki/images/link-store.png)

## Saving a link
When a Kafka message is received from [Cut link service](https://github.com/AvaPL/cut.it/wiki/Cut-link-service) it is saved to Elasticsearch and indexed.

## Retrieving a link
Retrieving a link is implemented as a simple REST endpoint. When the user uses GET on /_id_ endpoint, where _id_ is the ID received when cutting a link, the service retrieves a link from Elasticsearch and then redirects the user to related URI. Additionally for future uses it produces an event to Kafka with information that a particular link has been retrieved, which can be used in eg. a statistics service.