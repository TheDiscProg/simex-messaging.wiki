# Abstract
Software engineers often deal with micro-services, messaging queues, REST, SOAP, and normalised databases where relationships are broken to fit the micro-service setup. These things can make managing, understanding, and growing the system tricky. They can lead to bugs, security issues, and delays in getting project deadlines.
In this article, I’ll describe briefly of some of these challenges. In the articles that follow, I’ll describe a message API and architecture that, although not silver bullets, can tame these monsters!

# The Monster
Let’s quickly go over what we’re using today. I won’t go into every single term because I’m guessing you’re already pretty familiar with them since you’re reading this!
Most companies have moved away from big, single application servers in dedicated data centres to using micro-services in the cloud. These are usually accessible through Single Page Applications (SPAs) or mobile apps.
REST is probably the most common way to communicate over the network, but sometimes SOAP is used too, especially when talking between back-end services. Plus, messaging queues like RabbitMQ and Kafka are also used to share data between back-end services.
Load balancers, or gateways, like Nginx or Apache HTTP servers, help direct network traffic from the front-ends to the back-end instances.
Finally, at least from this article’s perspective, some of the micro-services will be accessing a few tables in the database. Some will use the cloud service provider’s databases, and others will set up their own. In addition to relational databases, software engineers have to contend with non-relational databases and caching services.
Micro-services tend to be, or read ‘should be’ here, small applications that are easy to understand and extend, so they shouldn’t be too hard for engineers to manage. The same goes for well-designed and documented monoliths, but that’s another story.
In this article, I’m going to focus on a few areas where these can become monsters.

# Network Communication
Micro-services can sometimes be a bit chatty or noisy! You might not think that this could get complicated or hard to manage. After all, network communication is usually just a request for info or a request to do something, but you’d be surprised!
As the application API grows, the configuration in the gateway/load balancer also grows. For REST, some information is in the protocol,  such as HTTP method and the URL, and some is in the request itself. It’s easy to miss removing disused APIs from the gateway’s forwarding rules or to misconfigure it.
With REST and SOAP, unless all front-ends and back-ends update at the same time, any updates in the request have to be managed or backward compatible. It’s not uncommon to see URLs like “/api/customer” and “/api/v2/customer” raising questions about whether one was replaced by the other or if both are still valid, leading to legacy code loitering around like a bad smell.
Messages sent on messaging queues are usually a class object encoded in JSON or some other form of encoding. There isn’t a quick way to know what the purpose of the messages on the queue is or who they’re for without digging into the code base. Again, some info is in the message sent and others are in the name of the message queue itself.
Finally, as requests from front-ends can generate more requests within backends, it’s hard to trace or connect back-end messages with front-end requests.

# Network Security
Back when data centres were still on-premises, I remember how we made sure to keep our sensitive data and applications safe with solid security practices. We used different levels of DMZ zones, with firewalls keeping different security zones separate. Internet-facing services like web servers were in one zone, application servers in another, and databases in yet another. The firewall security rules made sure there was never a direct connection from the Internet to either the application servers or databases. Some firewalls could even check the network for bad or malicious packets while also setting access rules.
Now that we’re using cloud services, we’re relying on the service providers to keep our networks secure. Even though a load balancer is there to connect the Internet to the back-end services, there’s still a direct link to those services, which could be a problem if there are zero-day vulnerabilities or software that hasn’t been updated. And to top it off, some micro-services are directly connected to databases, which could be hacked through things like SQL injection.
Finally, we have all heard of security breaches where sensitive data was stored on cloud storage without any access control.
This is not to say that cloud services are inherently insecure. Cloud service providers have invested massively in security infrastructure and have technical expertise to manage security, but, I am sure that you have seen, or even done it, security rules being relaxed just to test something or to make something work. Nevertheless, this is an ongoing debate between cloud security and on-premise security.

# Breaking Relational Database
Relational databases have been a game-changer in computing and data management for some time. They’ve made sure our data stays consistent with ACID properties, kept things organised with foreign key constraints, and helped us model data in a structured way. Plus, they’ve given us a neat way to query and update data. But, it seems like these benefits are sometimes lost when we use micro-services that only access, or should in theory. It’s like the software code in the application layer is doing the heavy lifting to enforce these properties.
As a result of this, there is a wide adoption of non-relational databases in the micro-service world.
Now, I’m not saying non-relational databases are useless—they’re great for different things! Relational databases were built to grow vertically, while some NoSQL databases are designed to spread out and grow horizontally. It’s easy to add more columns without messing with the existing schema, and so on.

# In Conclusion
In this article, I’ve touched on some of the complexities that software engineers often deal with. After all, we are modelling in code what is a complex business processes. And while we can’t avoid these complexities, they do mean our projects take longer to get ready and out there. Plus, they can sneak in bugs that are a real pain to track down and fix.
In the follow-up articles, I’ll discuss a messaging API called SIMEX and an architecture that tries to tackle both the network’s complexity and the security headaches, the monsters. However, there is no silver bullet!
