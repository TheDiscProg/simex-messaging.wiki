
# Abstract
In the previous article, I discussed some of the complexities that can arise in software engineering that can be compared to monsters. In this article, I am going to discuss a messaging format that can help us reduce complexity when it comes to network APIs. We all know that as the system grows, the number of APIs, whether using REST, SOAP or some other communication strategy, grows, introducing complexity into the system.

# Goal
Lets start with defining the goal of network communication that we should aim to achieve:
* There should be a single API for sending requests, regardless of what the request is.
* There should be a single API for collecting responses, regardless of what the original request was.
* The request/response should be separated so that a client, whether it is a mobile app, SPA, or some other device, can send multiple requests and pick up the response as and when needed.
* Adding or removing a service should not require any changes to the gateway configuration.
* The request/response message should contain all the information needed for humans to understand; for example, who it is from, for whom, and what the request is - there should be no reliance on information outside of the message, such as the HTTP method, the URL, the message queue name or exchange, etc.
This does mean, that once the gateway or the load balancer is configured and installed, it should not require any further changes nor modifications unless they are specific to the gateway’s software.
* Services that are Internet facing, i.e. that handle requests from the Internet, should never have a connection to data storage or databases that would compromise data in the event of compromised systems.

# Simple Message Exchange (Simex) API
So, how do we achieve the above goals? One way is by using the Simex message API. There is a single format for all types of requests and responses. In this section, I will describe the format using both Scala case class and the JSON format.
The Simex message is defined in Scala as:

```
case class Simex(
    destination: Endpoint,
    client: Client,
    originator: Originator,
    data: Vector[Datum]
) 
```
And in JSON format as:
```
{
  "destination": {…},
  "client": {…},
  "originator": {…},
  "data": […]
}
```

As can be seen from the format above, Simex message has four sections that are described in detail below.

## Endpoint
The endpoint describes the destination to which the message is sent, a service that will handle this message. The definition of endpoint is as follows:
```
case class Endpoint(
    resource: String,
    method: String,
    entity: Option[String],
	timestamp: Option[String],
    version: String = "v1"
)
```
And in JSON:
```
"destination" : {
  "resource" : “…”,
  "method" : “…”,
  "entity" : “…”,
  “timestamp” : “…”,
  "version" : “v1”,
}
```
Lets break down what each of the properties are:
* Resource - this is the name of the service that handles the request; one can compare the resource to the URL.
* Method - The following methods are supported:
    * Select - similar to GET in REST, or SELECT in SQL, used for getting data.
    * Update - similar to PUT in REST, or UPDATE in SQL, used for updating.
    * Insert - similar to POST in REST, or INSERT in SQL, used for adding new information.
    * Delete - similar to DELETE in REST, or DELETE or DROP in SQL, used for deleting data.
    * Process - used for executing some process or computation in the backend services, regardless of whether this results in a change in the backend.
    * Response - used for sending back a response.
* Entity - this is optional, but if a service can handle multiple business objects or entities, this can be used - see description below.
* Timestamp - this is optional and up to the engineers to decide what this string should be. It could be a the number of seconds since epoch, or a date time stamp that is human readable. 
* Version - Set to default “v1” to indicate version 1. See below for more information.

I think that most of the above should be fairly simple to understand, but an example can make it clear. Imagine that we have a service that handles customer authentication called “service.auth” that can handle username/password as well as 2FA or some other field in addition to username and password. Then, a request could look like:
```
"endpoint" : {
  "resource" : "service.auth",
  "method" : “select",
  “timestamp” : “123456”,
  "version": "v2"
}
```
Or, if using, entity:
```
"endpoint" : {
  "resource" : "service.auth",
  "method" : "select",
  "entity": "PIN",
  "version": "v1"
}
```

## Client
The client section describes who is sending this request or response. Here is the Scala and JSON description:
```
case class Client(
    clientId: String,
    requestId: String,
    sourceEndpoint: String,
    authorization: String
)
```
```
"client" : {
  "clientId" : "client1",
  "requestId" : "request1",
  "sourceEndpoint" : "client",
  "authorization" : "securitytoken"
}
```
* ClientId - this is a unique identifier for the client that generated this message.
* RequestId - each message sent by a particular client will generate a unique request ID.
* SourceEndpoint - just as there is an endpoint’s resource to which a message is sent, in the same way, the client that sends this message will have a unique source that generated the message. The client can have any number of sourceEndPoint.
* Authorization - this is a token, such as JWT tokens, or some other form of token that authenticates or authorises the client.

Just a little more information regarding both client and request ID: every single device or service in a system must have a unique identity. This would include clients such as mobile apps and SPAs. The combination of client and request ID will result in a unique identifier for the message.

## Originator
The originator section contains immutable information that was set by the originator. For example, a mobile app may have sent a request to the backend, and the backend, in order to send the response, will probably send multiple requests to other backend services. Each of these subsequent messages will include it as it received it. This enables engineers to easily trace the original and subsequent messages.
The format is as follows, Scala and JSON:
```
case class Originator(
    clientId: String,
    requestId: String,
    sourceEndpoint: String,
    originalToken: String,
    security: String,
    messageTTL: Option[Long]
)
```
```
"originator" : {
  "clientId" : "client1",
  "requestId" : "request1",
  "sourceEndpoint" : "client",
  "originalToken" : "security123",
  "security" : "1",
  "messageTTL" : 255
}
```

* ClientId - the unique ID of the client.
* RequestId - the original request ID of the message.
* SourceEndpoint - the resource that sent the message.
* OriginalToken - the authorisation token that was sent originally.
* Security - see below.
* MessageTTL - the only field that is a numerical - the TTL of the message. If it is 0, then it lasts forever. It is up to each organisation to determine how this field is used.

The security property deserves further explanation. There are three levels of security that a service must implement that are described simply as:
* “1” - Basic security. 
* “2” - Authorized.
* “3” - Original Token.

Although it is up to each system to determine how to implement these levels of security, but the basic idea is that each level, from 1 to 3, is increasing levels of security, either for the receiving services to act on the request, or for returning the response.
The message TTL can also be used by the system according to some design that is specific to the organisation.

## Data
In the Scala class, the data property is simply defined as:
```
data: Vector[Datum]
Where the Datum is defined as:
case class Datum(
    field: String,
    check: Option[String],
    value: Xor[String, Vector[Datum]]
)
```
The `Xor` class is a case class like `Either` where it can contain, as above, either a string or another list of `Datum`, but not both nor neither - it must contain one or the other. `Xor` was used rather than `Either` as `Either` can be `Left`, to represent error, or `Right` to contain a successful result. In the case of `Xor`, either values are valid results and does not indicate an error. The use of `Xor` allows us to have nested fields and has a number of other benefits.
Here is the data field in JSON with example for authentication:
```
"data" : [
  {
    "field" : "username",
    "check" : null,
    "value" : "tester@test.com"
  },
  {
    "field" : "password",
    "check" : null,
    "value" : "password1234"
  }
]
```
So, basically, data contains a list of property name and value, as a string or another list of name/value properties.
The check field is optional, but could be used. For example, if we want to get some data between a particular range, then the check field can be used to indicate greater than and less than. But, once again, it is up to the software engineers to determine how to use this field.
Using strings to represent values has a number of advantages:
* It’s easier to encode and decode as we know that the value is always a string.
* We can override the toString methods in the classes that we want to encode to remove any ambiguity. For example, “£10.00” is less ambiguous  than 1000, and same for “15 October 2025 13:13:00GMT” than 1760533980000.

# Benefits of Simex Message
So, here we have a message that:
* Can be used to encode any information in the data section.
* Contains not just data but all other information necessary for services to handle and engineers to trace and understand.

Using Simex messages in applications has resulted in a particular architectural design that will be discussed in the next article.

There is a related Scala project for [encoders and decoders](https://github.com/TheDiscProg/simex-messaging-codec) that can encode/decode
case classes to set the `data` field or read from it. 

# Future Work
Currently, the Simex library is available for the Scala language. However, here are is a list of future work:
* Library for Simex message in Typescript.
* Library for Simex in other languages.


