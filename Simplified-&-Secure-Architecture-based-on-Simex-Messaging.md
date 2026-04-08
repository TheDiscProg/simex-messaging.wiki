# Simex Messaging Oriented Architecture (SiMOA)

Although there is nothing to stop you from using Simex messages in any architectural style, REST, SOAP, etc. but we did find that by using Simex within a micro-service architecture naturally leads to an architectural style that we have called SiMOA. The main benefits of SiMOA are:

* Event driven - both frontends and backend services
* Higher level of security
* Leverages best practices

Big claims but lets explain! To do this, we will imagine a system in one of the cloud service providers and describe ingress/egress, and backend service.

## Frontend Apps
We found that with frontend apps, especially those that are multithreaded, we can fire off a request to the backend, we can do some other stuff (like set up the interface etc.) and pick up the response when we need it. For example, in REST, the frontend will send a request, such as GET some resource, and then wait for a response. With SiMOA, the frontend sends the simex request, and can pick up the request when it wants to as each request has a unique ID.

## Load Balancer
Normally, to provide resilience, there may be more than one load balancer, that will send HTTP requests to the backend. As long as the API Gateway doesn't change, the load balancers will simply forward the requests to the API gateway.

In many cases, load balancers will act as the HTTPS TLS termination endpoint, so that API gateway can direct the request to the appropriate endpoint instance. The issue with this is that all data is in cleartext after the load balancer. In a system that is based on **zero trust**, this not acceptable.

With Simex, although the load balancers are still the TLS termination point, there is no reason why the _data_ section cannot be encrypted. This way, only the meta-data is visible, but not the actual data.

## API Gateways
Normally, the API gateway's responsibilities include:
* Verify authorisation, for example by checking JWT token;
* Direct the request to the appropriate backend services that handle the request;
* Load balance the requests across multiple instances;
* Rate limit to avoid Denial-of-Service (both DoS and DDoS);
* Certain security measures, such as deny services coming from certain regions.

As simex requests come, the gateway can carry out it's normal functions. However, there is one area where SiMOA does help with security and complexity: No changes need to be made to the gateway once set up. As will be seen from below, there are only two, yes... 2, endpoints in SiMOA: the endpoint for drop-off service and the endpoint for collection service. These are static - they should never change. This makes gateway management much simpler, less prone to errors, and no forwarding URLs still in configuration for services that have either been removed or changed!

## Drop Off Service (DOS)
Frontends only know about one endpoint to which all requests go to. When the DOS receives a request, it simply sends a HTTP status 204 No Content. That's it!
The DOS then will put this on the messaging queue, such as on RabbitMQ.

## Collection Point Service (CPS)
When a response is ready by the service/resource orchestrator, it will send the simex response to CPS. When CPS recieves a request from the frontends for that response, identified by the request and client ID, provided that it passes security checks, it will hand the response with 200 OK.

## Backend Services/Orchestrator
Backend services that provide a resource/service to frontends will listen on the messaging queue and respond. The instance that has recieved the request will become the orchestrator and will, if necessary, send requests to other services. On receiving the responses, it will compile the response and send it to the CPS.

You will notice that the backend services normally do not connect to a database or data storage. Any such are handled by database application services.

Another advantage of SiMOA is that we can easily add additional services, remove services, and change services without having to make changes to the API gateway or any other infrastructure not related to the backend service. Since much of the messaging queue can be encoded in the software, we need to make very little changes to the rest of the system.

## Database Service
Any updates/inserts are put on Kafka topic. As there is only one database application service (DBS), although there may be more than one instance of it, it either listens for read requests on the messaging queue, or for updates/inserts on the Kafka topic.

The real advantages of this are:

* Database table relations can follow good SQL design principles;
* DBS can be protected by moving it to a separate security zone;
* DBS servers can be hardened for extra security.
