# Design
**cut.it** is designed to be:
* Reactive
* Asynchronous
* Event-driven
* Platform independent
* Horizontally scalable

# Technologies
**cut.it** aims to use the following technologies:
* Apache Kafka - allows to manage events using messages
* Elasticsearch - data store which provides fast searching
* Docker - for managing resilient microservices in containers
* sbt - building, testing and managing the project modules
* Angular - delivering user-friendly interface
* GitHub CI/CD - to automate building, testing and deployment

***

# Architecture

![Architecture](https://github.com/AvaPL/cut.it/blob/master/wiki/images/cut.it.png)

The image above shows basic idea that can be expanded further in the future. There are two core microservices, one for cutting links and one for retrieving them. This kind of split allows us to scale horizontally most important part - the link store. The demand for this part of app is higher than the part responsible for cutting links.

Both services send Kafka messages with events that can be used to monitor the system in a separate service dedicated to stats aggregation.