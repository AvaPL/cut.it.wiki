Cut link service is used to cut links and send them to Kafka. The logic that it handles is presented on the following diagram:

![cut-link](https://github.com/AvaPL/cut.it/blob/master/wiki/images/cut-link.png)

Link cutting is executed using a GraphQL mutation. There is a /graphiql endpoint so it can be easily executed manually too. Example mutation for cutting a link looks like this:
```graphql
mutation Cut {
  cutLink(uri: "https://github.com/AvaPL") {
    id
    uri
    created
  }
}
```
The ID returned by the mutation is then used by [Link store service](https://github.com/AvaPL/cut.it/wiki/Link-store-service) to retrieve the link and redirect to provided URI.