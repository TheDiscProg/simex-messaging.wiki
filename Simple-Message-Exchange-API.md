
# SIMEX Message
## Simple Message Exchange (Simex) API
There is a single format for all types of requests and responses, with only the `data` attribute changing for different data. How it is transmitted 'on the wire' or serialised (JSON, XML, Binary etc.), depends on the application.
The Simex message is defined in Scala as:

```
case class Simex[A](
    destination: Destination,
    client: Client,
    originator: Originator,
    timestamp: String,
    data: A
)
```


As can be seen from the above, Simex message has four fields that are described in detail below along the timestamp.

## Destination
The `Destination` defines the service that will handle the message. It is defined as:

```
case class Destination(
    service: String,
    resource: String,
    resourceId: Option[String],
    operation: Operation,
    version: String = "v1"
)
```


Lets break down what each of the properties are:
* Service - this is the name of the service that handles the request.
* Resource - this is the name business resource that's being queried.
* ResourceId - this is the ID of the resource
* Operation - The following methods are supported:
    * Select - similar to GET in REST, or SELECT in SQL, used for getting data.
    * Update - similar to PATCH/PUT in REST, or UPDATE in SQL, used for updating.
    * Insert - similar to POST in REST, or INSERT in SQL, used for adding new information.
    * Delete - similar to DELETE in REST, or DELETE or DROP in SQL, used for deleting data.
    * Process - used for executing some process or computation in the backend services, regardless of whether this results in a change in the backend.
    * Response - this message is a reponse - otherwise it's a request of some kind.
* Version - Set to default “v1” to indicate version 1, but as the APIs evolve and to maintain backward compatibility, versioning can be used.


## Client
The client section describes who is sending this request or response:
```
case class Client(
    clientId: String,
    requestId: String,
    service: String,
    authorization: String
)
```

* ClientId - this is a unique identifier for the client that generated this message (this should be unique across the application)
* RequestId - each message sent by a particular client will generate a unique request ID.
* Service - this is the name of the service, hosted on the client `clientId`, that sent this request.
* Authorization - a security string that authenticates or authorises the client to send this request.

Just a little more information regarding both client and request ID: every single device or service in a system must have a unique identity. This would include clients such as mobile apps and SPAs. The combination of client and request ID will result in a unique identifier for the message.

## Originator
The originator section contains immutable information that was set by the originator. For example, a mobile app may have sent a request to the backend, and the backend, in order to send the response, will probably send multiple requests to other backend services. Each of these subsequent messages will include it as it received it. This enables engineers to easily trace the original and subsequent messages:
```
case class Originator(
    clientId: String,
    requestId: String,
    service: String,
    originalToken: String
)
```

* ClientId - the unique ID of the client.
* RequestId - the original request ID of the message.
* service - the service that sent the message.
* OriginalToken - the authorisation token that was sent originally by the client that started this process.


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
* Improves traceability in logs - it's easy to see how the system handles are request.

Using Simex messages in applications has resulted in a particular event-driven architectural design - see [SIMOA Page for more information.](https://github.com/TheDiscProg/simex-messaging/wiki/Simplified-&-Secure-Architecture-based-on-Simex-Messaging)



