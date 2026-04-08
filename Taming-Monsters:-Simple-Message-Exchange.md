
# SIMEX Message
## Simple Message Exchange (Simex) API
There is a single format for all types of requests and responses, with only the `data` attribute changing for different data. How it is transmitted 'on the wire' or serialised (JSON, XML, Binary etc.), depends on the application.
The Simex message is defined in Scala as:

```
case class Simex[A](
    destination: Endpoint,
    client: Client,
    originator: Originator,
    data: A
) 
```


As can be seen from the above, Simex message has four fields that are described in detail below.

## Endpoint
The endpoint describes the destination to which the message is sent, a service that will handle this message. The definition of endpoint is as follows:
```
case class Endpoint(
    resource: String,
    method: String,
    entity: Option[String],
    timestamp: Option[String],
    version: String = "v1".  // default - in case you foreget to do versioning!
)
```

Lets break down what each of the properties are:
* Resource - this is the name of the service that handles the request or the resource that's being queried.
* Method - The following methods are supported:
    * Select - similar to GET in REST, or SELECT in SQL, used for getting data.
    * Update - similar to PATCH/PUT in REST, or UPDATE in SQL, used for updating.
    * Insert - similar to POST in REST, or INSERT in SQL, used for adding new information.
    * Delete - similar to DELETE in REST, or DELETE or DROP in SQL, used for deleting data.
    * Process - used for executing some process or computation in the backend services, regardless of whether this results in a change in the backend.
    * Response - this message is a reponse - otherwise it's a request of some kind.
* Entity - this is optional, but if a service can handle multiple business objects or entities within a service endpoint, this can be used - see description below.
* Timestamp - this is optional and up to the engineers to decide what this string should be. It could be a the number of seconds since epoch, or a date time stamp that is human readable. 
* Version - Set to default “v1” to indicate version 1.


## Client
The client section describes who is sending this request or response:
```
case class Client(
    clientId: String,
    requestId: String,
    sourceEndpoint: String,
    authorization: String
)
```

* ClientId - this is a unique identifier for the client that generated this message.
* RequestId - each message sent by a particular client will generate a unique request ID.
* SourceEndpoint - just as there is an endpoint’s resource to which a message is sent, in the same way, the client that sends this message will have a unique source that generated the message. The client can have any number of sourceEndPoint.
* Authorization - this is a token, such as JWT tokens, or some other form of token that authenticates or authorises the client.

Just a little more information regarding both client and request ID: every single device or service in a system must have a unique identity. This would include clients such as mobile apps and SPAs. The combination of client and request ID will result in a unique identifier for the message.

## Originator
The originator section contains immutable information that was set by the originator. For example, a mobile app may have sent a request to the backend, and the backend, in order to send the response, will probably send multiple requests to other backend services. Each of these subsequent messages will include it as it received it. This enables engineers to easily trace the original and subsequent messages:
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

* ClientId - the unique ID of the client.
* RequestId - the original request ID of the message.
* SourceEndpoint - the resource that sent the message.
* OriginalToken - the authorisation token that was sent originally.
* Security - see below.
* MessageTTL - the only field that is a numerical - the TTL of the message. If it is 0, then it lasts forever. It is up to each organisation to determine how this field is used.

There are three levels of security that simex-messaging implements by default:
* “1” - Basic security - a simple token (this is not protected) will suffice to gain access to a particular service.
* “2” - Authorized - an authorisation token must be presented to gain access to a particular service.
* “3” - Original Token - in addition to authorisation token, the original authorisation token must also be presented.

However, as this is a string value with no restrictions, organisations are free to implement their own security.

You might be wondering why the security level is set by the client, or the originator of the request, and not the service that receives the request. As should be the case with everything, the service handling the request should implements it's own security protocol. The level of security should be determined by the receiving service. However, there _are cases where, for some sensitive data, the client might impose on the endpoint further checks_. This enables all upstream services to impose additional checks.


## Data
In the Scala class, the data property is the type parameter:
```
data: A
Where the A can be defined as:
case class SomeType(...)
```

## Benefits of Simex Message
So, here we have a message that:
* Can be used to encode any information in the data section;
* The data section can be encrypted but the rest of the message can remain clear, making it easier to log, trace without compromising security;
* Contains not just data but all other information necessary for services to handle and engineers to trace and understand.

Using Simex messages in applications has resulted in a particular event-driven architectural design.



