# Design
**cut.it** is designed to be:
* Reactive
* Asynchronous
* Event-driven
* Platform independent
* Horizontally scalable

# Technologies
**cut.it** aims to use the following technologies:
* [Apache Kafka](https://kafka.apache.org/) - allows to manage events using messages
* [Elasticsearch](https://www.elastic.co/elasticsearch/) - data store which provides fast searching
* [Docker](https://www.docker.com/) - for managing resilient microservices in containers
* [sbt](https://www.scala-sbt.org/) - building, testing and managing the project modules
* [Angular](https://angular.io/) - delivering user-friendly interface
* [GitHub CI/CD](https://docs.github.com/en/free-pro-team@latest/actions/guides/about-continuous-integration) - to automate building, testing and deployment

***

# Architecture
![Architecture](https://github.com/AvaPL/cut.it/blob/master/wiki/images/cui.it.png)

The image above shows basic idea that can be expanded further in the future. There are two core microservices, one for cutting links and one for retrieving them. This kind of split allows us to scale horizontally most important part - the link store. The demand for this part of app is higher than the part responsible for cutting links.

Both services send Kafka messages with events that can be used to monitor the system in a separate service dedicated to stats aggregation.