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

# Cutting a link
Cutting a link is the main functionality of **cut.it**. It shrinks long, meaningless links to shorter (_although still meaningless in most cases_) ones.

![Cut a link](https://github.com/AvaPL/cut.it/blob/master/wiki/images/cut_a_link.png)

User pastes a link into an input field and presses a button. Then UI performs a GraphQL mutation. GraphQL service transforms the mutation into a Kafka message and passes it to appropriate topic. Then link service receives a request to cut the link. It creates a shortened link, saves it to Elasticsearch and sends it to Kafka as a message. GraphQL service receives the message and sends the link to UI. Now the user can freely use it.

# Uncutting a link
Uncutting a link is a process of retrieving the original link which was saved to Elasticsearch.

![Uncut a link](https://github.com/AvaPL/cut.it/blob/master/wiki/images/uncut_a_link.png)

The process is similar to cutting a link but this time UI waits for a redirection based on the link retrieved from Elasticsearch by the link service. 