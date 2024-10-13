---
author: Arihant Bedagkar
title: system-design-notes
created on: 30-12-2023, 06:19 PM
tags:
  - system_design
  - api
  - clarifying_questions
  - sharding
  - acid
  - base
  - rdbms
  - nosql
---
## List of Clarifying Questions

1. **Requirements Clarification:**
    - What are the functional requirements of the system?
    - What are the non-functional requirements of the system?
    - Are there any specific latency requirements (low/high)?

2. **User and Traffic Clarification:**
    - Who are the primary users of the system?
    - How many Daily Active Users (DAU) are we expecting?
    - Are there peak usage times or any expected growth in users?

3. **Data Model, Storage and APIs:**
    - What types of data will the system handle (text/image/video or combination), and what is the expected volume of data?
    - How frequently will data be read and written (read-heavy/write-heavy)?
    - Do we need to draw out the database schemas and the relationships?
    - Do we need to write the API endpoints?

4. **System Constraints:**
    - What is the company's existing technology stack?
    - Is this a mobile app? or a web app? or both?
    - What are the budget and timeline constraints for the project?

5. **Scalability Requirements:**
    - How do we envision the system scaling over time?
    - Do we need to design for horizontal or vertical scalability?

6. **Availability and Fault Tolerance:**
    - What are the system's availability requirements (uptime)?
    - Are we considering any disaster recovery data centers?

7. **Security Considerations:**
    - What are the security requirements for the system?
    - Are there any compliance standards that need to be followed?
    - Do we need to consider rate limiting or throttling?

8. **Monitoring and Analytics:**
    - What are the key metrics we should monitor?
    - Are there any specific analytics or reporting requirements?

## API Architecture Styles

### SOAP (Simple Object Access Protocol)

It is a protocol that allows programs running on disparate OS to communicate using HTTP and XML. It is platform-independent, and can be used across any programming language, making it versatile. It is heavily used in financial services and payment gateways in enterprise applications. It is complex and verbose and hence is not suitable for light weight mobile applications.

#### Pros

- Highly secure and reliable.
- Provides features beyond simple authentication.
- Provides ACID compliant transactions, which ensures consistency during a service failure.

#### Cons

- It requires more bandwidth and resources due to their verbose nature.
- It is less suitable for simple, ad hoc integrations due to its complexity.

### REST (Representational State Transfer)

It is resource-based and uses HTTP protocol methods. It is stateless, meaning each HTTP request from the client to the server must contain all the information needed to understand and fulfill the request.

#### Pros

- It is highly popular and easy to implement and use.
- RESTful services automatically work with proxies and gateways.

#### Cons

- It can lead to ambiguities in API design.
- It may result in data over-fetching or under-fetching.
- It is not suitable for real-time data exchange.

### GraphQL

GraphQL is an open-source data query and manipulation language for APIs. It allows clients to specify the structure of the data needed in the form of a schema, enabling servers to return precisely the data clients want to see.

#### Pros

- It solves the problem of data over-fetching or under-fetching.
- It allows fetching data from multiple resources in a single request.
- Flexible querying capabilities.

#### Cons

- It has a steep learning curve due to its uniqueness.
- Its queries are harder to cache at the network level due to the requests being POST in nature.
- It requires more processing on the server side to fulfill the schema-based requests.

### gRPC (Google Remote Procedure Call)

gRPC is a modern and high-performance, open-source framework. It uses Protocol Buffers (protobuf) as its interface definition language, allowing it to serialize structured data.

#### Pros

- Binary data format and HTTP/2 support make gRPC faster and more efficient.
- It is programming language agnostic.
- It is great for data exchanges between microservices.

#### Cons

- It requires the use of protobuf and additional tools making it highly complex.
- It is not universally supported in all browsers yet.

### WebSocket

WebSocket is a protocol providing full-duplex communications channels over a single TCP connection. It allows servers to push real-time updates to clients, making it ideal for chat apps, real-time gaming, and live feeds.

#### Pros

- It provides real-time, low-latency and bidirectional communication.
- It reduces latency by keeping an open connection to the server.

#### Cons

- It can be resource-intensive, causing problems with scaling.
- It may require additional safeguards as it bypasses the standard HTTP security model.

### WebHook

WebHooks are “user-defined HTTP callbacks.” They provide a mechanism for notifying applications or services about specific events.

#### Pros

- It allows for real-time data delivery.
- It is simple to implement and use.

#### Cons

- It is not secure and requires careful handling to avoid exposing sensitive data.
- It is unreliable and without proper error handling, can lead to data loss.

### MQTT (Message Queuing Telemetry Transport)

MQTT is a publish/subscribe, extremely simple and lightweight messaging protocol. It’s designed for constrained devices and low-bandwidth, high-latency networks.

#### Pros

- It is efficient and reliable, ideal for IoT devices.
- It works well in unreliable or low-bandwidth environments.

#### Cons

- It lacks advanced features like message querying.
- It does not inherently support security mechanisms.

### AMQP (Advanced Message Queuing Protocol)

AMQP is a standard for message-oriented middleware. It offers features like message orientation, queuing, routing, reliability, and security.

#### Pros

- It offers assured message delivery and transaction management.
- It supports flexible messaging patterns.

#### Cons

- It has steep learning curve due to its extensive feature set.
- It has a heavier network footprint compared to MQTT.

### Conclusion

- SOAP, with its strong security standards, is ideal for complex enterprise environments that need a high level of security and transactional requirements.
- REST, on the other hand, stands out for its simplicity and scalability, making it the perfect choice for public APIs serving mobile and browser clients.
- GraphQL can be a powerful tool when the application needs to gather data from various resources efficiently.
- gRPC is the go-to choice when speed and performance are critical.
- WebSocket shines when real-time communication is needed.
- WebHook is a straightforward way to enable applications to react to events. - MQTT, with its efficiency and reliability, makes it the ideal choice for IoT applications, especially in unreliable networks.
- AMQP, despite its complexity, provides robust features necessary for applications requiring complex messaging patterns.

## Algorithms

### Consistent Hashing (Load Balancing)

### Geohash (Geo-Indexing)

### Quadtree (Geo-Indexing)

### Leaky Bucket (Rate Limiter)

### Token Bucket (Rate Limiter)

### Trie (Search)

### Bloom Filter (Fast Existence Check)

### Raft/Paxos (Consensus)

## Sharding

Sharding is a database scaling technique that involves dividing a large database into smaller, more manageable pieces called shards, and each shard is stored on a separate server or cluster.

Before optimizing querying the database using sharding, check for the following points:
- Can we perform query optimization?
- Can we perform schema indexing?
- Can we perform data caching?
- Can we perform schema de-normalization?
- Can we perform database partitioning?

### When to Use Sharding?

- Extremely large datasets that exceed the capacity of a single server.
- High volume of read operations.
- Horizontal scalability is needed as data and query load increase.
- For distributing data across different geographic locations.
- To isolate different workloads onto separate shards.
- Data can be naturally partitioned based on certain criteria, such as customer location or product categories.
- Cost-effective solution than vertical scaling.
- Separating read and write operations is beneficial for optimizing system performance.

### When Not to Use Sharding?

- Small datasets or applications where data growth is predictable.
- High volume of write operations.
- Simplicity in data management is a higher priority than scalability.
- Workload is consistent and predictable, and existing database optimization techniques are sufficient.
- Resources are limited.
- No clear criteria for partitioning data, and the data relationships are highly interconnected.
- Vertical scaling or using read replicas, can adequately address performance requirements.
- No requirements for distributing data across different geographic locations.

### Horizontal Sharding (Sharding by Rows)

Horizontal sharding is partitioning of table by dividing its rows into subsets called shards. Each shard contains a portion of the data based on a specific criteria (e.g., range of values, hash function on a column).

#### Example

If we have a customer table, we can horizontally shard it based on the geographic location of customers. Each shard would then contain customer records for a specific region.

Original data set:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Horizontal shards:
Shard $1$:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |

Shard $2$:

| Customer ID | Name  | Age | Location |
| ----------- | ----- | --- | -------- |
| 4           | Priya | 19  | India    |
| 5           | Rahul | 19  | India    |

#### Benefits

- Enables distributing the workload across multiple servers.
- Facilitates parallel processing for read and write operations.
- Helps in adding more servers to the system as data grows, achieving horizontal scalability.

#### Challenges

- Complexity in managing distributed transactions and maintaining consistency.
- Join operations across shards can be challenging.
- Balancing data distribution and query performance can require careful planning.

### Vertical Sharding (Sharding by Columns)

Vertical sharding involves partitioning a database table by dividing its columns into subsets. Each shard contains a subset of columns, and different shards may be stored on separate servers.

#### Example

If we have a customer table, we can vertically shard it keeping the name and age of the customers in one shard and the geographic location in another shard.

Original data set:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Vertical shards:
Shard $1$:

| Customer ID | Name    | Age |
| ----------- | ------- | --- |
| 1           | Amy     | 21  |
| 2           | Jack    | 20  |
| 3           | Matthew | 22  |
| 4           | Priya   | 19  |
| 5           | Rahul   | 19  |

Shard $2$:

| Customer ID | Location |
| ----------- | -------- |
| 1           | US       |
| 2           | US       |
| 3           | US       |
| 4           | India    |
| 5           | India    |

#### Benefits

- Allows distributing different aspects of data across servers.
- Can be useful when certain columns are rarely accessed, optimizing storage and retrieval for specific use cases.
- May simplify certain types of queries by reducing the number of columns involved.

#### Challenges

- Increased complexity in managing schema changes and data consistency.
- Join operations may still be required, potentially impacting performance.
- May not provide the same level of scalability as horizontal sharding for certain workloads.

### Hybrid Sharding

Hybrid sharding combines both horizontal and vertical sharding strategies. In this approach, data is partitioned both by rows and by columns.

#### Example

If we have a customer table, we can horizontally shard it based on the geographic location of customers and vertically shard it keeping the name and age of the customers in one shard and the geographic location in another shard.

Original data set:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Hybrid shards:
Shard $1$:

| Customer ID | Name    | Age |
| ----------- | ------- | --- |
| 1           | Amy     | 21  |
| 2           | Jack    | 20  |
| 3           | Matthew | 22  |
| 4           | Priya   | 19  |
| 5           | Rahul   | 19  |

Shard $2$:

| Customer ID | Location |
| ----------- | -------- |
| 1           | US       |
| 2           | US       |
| 3           | US       |

Shard $3$:

| Customer ID | Location |
| ----------- | -------- |
| 4           | India    |
| 5           | India    |

#### Benefits

- Allows for fine-grained control over data distribution.
- Can provide a balance between the advantages and challenges of horizontal and vertical sharding.
- Enables customization based on the specific characteristics of different data entities.

#### Challenges

- Requires careful planning and consideration of the unique requirements of each data entity.
- Introduces additional complexity in terms of both data distribution and query optimization.

### Difference between Sharding and Partitioning

In both horizontal sharding and partitioning, the data is split on rows and each split contains all the columns. Horizontal sharding can be thought of as a form of data partition, but the difference is that in sharding the data is spread across multiple systems, whereas in partitioning, it is not. Partitioning happens within a single database instance.

### Sharding Architecture

#### Key-based Sharding

In key-based sharding, which is also known as hash-based sharding, the data is plugged into a hash function to determine which shard each data value must go to. The hash value is the shard id.

##### Example

Original data set:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Let's say we decide to use the **Customer ID** as the sharding key and employ a hash function to determine which shard a user belongs to. Here's a possible sharding configuration for $3$ shards:

Hash function: $\text{(Customer ID)} \% 3$

Shard $1$ (Hash $=$ $0$):

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 3           | Matthew | 22  | US       |

Shard $2$ (Hash $=$ $1$):

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 4           | Priya   | 19  | India    |

Shard $3$ (Hash $=$ $2$):

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 2           | Jack    | 20  | US       |
| 5           | Rahul   | 19  | India    |

##### Advantages

- Suitable for distributing data evenly to prevent hotspots.
- No need to maintain a data map, since data is distributed algorithmically.

##### Disadvantages

- Difficult to dynamically add or remove database. Can be solved by implementing **consistent hashing**.
- During data rebalancing, both new and old hashing functions could become invalid.
- During migration, servers cannot write any new data, which may lead to application downtime.

#### Range-based Sharding

Range-based sharding involves sharding data according to the ranges of a given value. The range is based on a field, which is known as the shard key.

##### Example

Original data set:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Let's say we want to shard the database based on the **Age**. Here's a possible sharding configuration for $2$ shards:

Shard $1$ ($0$ $\lt$ Age $\lt$ $21$):

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 2           | Jack    | 20  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Shard $2$ ($21$ $\le$ Age):

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 3           | Matthew | 22  | US       |

##### Advantages

- Straightforward implementation.
- Simple algorithm since different shards have identical schema to each other, as well as the original database.

##### Disadvantages

- May create database hotspots, since data could be unevenly distributed.
- A poor choice of shard key could create unbalanced shards and adversely impact performance.

#### Directory-based Sharding

In directory-based sharding, a lookup table is created and maintained. It uses a shard key to track which shard holds what kind of data.

##### Example

Original data set:

| Customer ID | Name    | Age | Location |
| ----------- | ------- | --- | -------- |
| 1           | Amy     | 21  | US       |
| 2           | Jack    | 20  | US       |
| 3           | Matthew | 22  | US       |
| 4           | Priya   | 19  | India    |
| 5           | Rahul   | 19  | India    |

Let's create a lookup table for **Location**. Here's a possible sharding configuration for $2$ location-based shards:

Lookup table:

| Location | Shard ID |
| -------- | -------- |
| US       | S1       |
| India    | S2       |

Shard $S1$:

| Customer ID | Name    | Age |
| ----------- | ------- | --- |
| 1           | Amy     | 21  |
| 2           | Jack    | 20  |
| 3           | Matthew | 22  |

Shard $S2$:

| Customer ID | Name    | Age |
| ----------- | ------- | --- |
| 4           | Priya   | 19  |
| 5           | Rahul   | 19  |

##### Advantages

- Provides greater flexibility in terms of dynamically assigning data to shards.
- Superior to key-based sharding because it doesn't require a hash function.
- Superior to range-based sharding since it ties each key to its own specific shard.

##### Disadvantages

- Can have a negative impact on application performance because it requires connection to the lookup table before every query or write.
- Corruption or failure of the lookup table could lead to data loss or accessibility issues.

## ACID vs BASE

### ACID Model

- **Atomic:** All operations on a transaction succeed (create, read, update, delete, rollback).
- **Consistent:** Database is consistent after a rollback.
- **Isolated:** Each transaction is independent of each other and run sequentially.
- **Durable:** Results of applying a transaction is permanent even in failure.

### ACID Use Cases

- Data storage is highly regulated in industries like finance, healthcare, and government administration. ACID-compliant database will always retrieve up-to-date data.
- Ease of use and stability in many small-to-medium-scale enterprises.

### ACID Databases

All SQL engines, Neo4j, and MongoDB. Any database which provides write consistency is ACID-compliant.

### BASE Model

- **Basic Availability:** The database appears to work most of the time.
- **Soft-state:** Database don't have to be write-consistent nor do replicas have to be mutually consistent all the time.
- **Eventual consistency:** Database exhibit consistency at some later point (usually lazily at read time).

### BASE Use Cases

- Data storage is highly unregulated in large companies that process several terabytes or more of data every day. The large scale of these companies means that they reach a point where the overhead from ACID compliance starts to hurt operations.
- A startup that predicts that the amount of data it processes will grow quickly may want to use a BASE-compliant database to avoid a potential migration process down the line.

### BASE Databases

BigTable and DynamoDB, as well as Cassandra and Hadoop.

## Relational vs NoSQL

### Relational Database

#### When to Use?

- Data has a well-defined structure.
- Transactions and ACID compliance are crucial.
- Complex queries involving multiple tables are common.
- Need for strong consistency and integrity.

#### Advantages

- Data integrity through ACID properties.
- Support for complex queries.
- Mature and well-established technology.

#### Disadvantages

- Scalability challenges for large-scale distributed systems.
- Schema changes can be complex and time-consuming.
- Not well-suited for unstructured or rapidly changing data.

### NoSQL Database

#### When to Use?

- Need to handle large volumes of unstructured or semi-structured data.
- Scalability and high performance are critical.
- Rapid development and flexibility are prioritized.

#### Advantages

- Horizontal scalability for distributed systems.
- Schema flexibility allows handling diverse data types.
- Better performance for certain types of queries.

#### Disadvantages

- Lack of standardization in query language.
- Limited support for complex transactions.
- May sacrifice some consistency for scalability in certain models.

## CAP Theorem

### Achieving Consistency

1. **Synchronous Replication:** Use synchronous replication to ensure that write operations on a node are acknowledged only after they are replicated to other nodes.

2. **Quorums:** Require a quorum (a majority) of nodes to agree on a write or read operation before it is considered successful.

3. **Consensus Algorithms:** Implement consensus algorithms like Paxos or Raft to achieve agreement among distributed nodes about the order of operations.

4. **Strict Serializability:** Enforce strict serializability to ensure that operations appear instantaneously at some point between their invocation and response.

5. **Two-Phase Commit (2PC):** Use the two-phase commit protocol to achieve atomic transactions across multiple nodes.

6. **Linearizability:** Design the system to provide linearizability, ensuring that the order of operations appears as if there is a single, instantaneous point of execution.

7. **Global Locking:** Implement global locking mechanisms to prevent concurrent access to shared resources.

8. **ACID Transactions:** Employ ACID (Atomicity, Consistency, Isolation, Durability) transactions to maintain consistency in the face of failures.

9. **Versioning and Snapshot Isolation:** Implement versioning mechanisms and snapshot isolation to manage concurrent access to data.

10. **Timestamps:** Use timestamps to order events and operations, ensuring consistency in distributed systems.

11. **Read and Write Quorums:** Utilize separate quorums for read and write operations to balance consistency and availability.

12. **Consistency Models:** Choose a specific consistency model (e.g., eventual consistency, strong consistency) based on system requirements.

### Achieving Availability

1. **Redundancy:** Use redundant components (hardware, software, or data) to ensure that if one fails, another can take over seamlessly.

2. **Load Balancing:** Distribute incoming traffic across multiple servers to prevent any single server from being overwhelmed.

3. **Failover Mechanisms:** Implement failover mechanisms to automatically switch to backup systems or components in case of a failure.

4. **Geographic Distribution:** Deploy system components across multiple geographic locations to minimize the impact of regional failures or disasters.

5. **Distributed Caching:** Utilize distributed caching to reduce the load on backend services and improve response times.

6. **Content Delivery Networks (CDNs):** Use CDNs to cache and serve static content from servers located strategically around the world, reducing latency.

7. **Microservices Architecture:** Break down the system into smaller, independent microservices that can be deployed, updated, and scaled independently.

8. **Autoscaling:** Automatically adjust the number of resources (such as servers) based on the current load, scaling up or down as needed.

9. **Health Checks and Monitoring:** Implement health checks to continuously monitor the status of system components and respond to issues proactively.

10. **Stateless Design:** Design components to be stateless whenever possible, enabling easier scaling and fault tolerance.

11. **Database Replication:** Replicate databases across multiple nodes to ensure data availability and minimize the impact of database failures.

## Message Communication Techniques

1. Polling: HTTP
2. Long Polling: HTTP
3. Websocket: TCP
4. Peer-Peer (XML-based): XMPP

## Caching

1. **Browser Cache:** Caches the HTTP Responses based on the expiration policy in the response header.
2. **CDN:** CDN itself is a cache system, if the request cannot be fulfilled from the CDN, then the request is fulfilled from the origin server and cached onto the CDN.
3. **Load Balancer Cache:** Caches HTTP responses from backend servers.
4. **Message Broker:** Kafka caches messages on disk allowing consumers to consume message at their own pace.
5. **Distributed Cache:** Redis can store key-value pairs in memory providing high read performance.
6. **Search Cache:** Elasticsearch can index data for document and log search.

## Working of CDN

Client communicates to CDN in two ways: a CDN server at any given location is called as Point of Presence (PoP) server.
- **DNS:** All the PoP servers have their own IP and the DNS server resolves the IP of the nearest PoP server when client makes some request to the CDN.
- **AnyCast:** All the PoP servers have same IP and the AnyCast server resolves the IP of the nearest PoP server when client makes some request to the CDN.

## What is API Gateway

It provides the following features
- Authentication and authorization and security policy enforcements
- Load balancing and circuit breaking
- Protocol translation and service discovery
- Monitoring, logging, analytics and billing
- Caching

Steps:
1. HTTP or RESTful request comes in.
2. Parameter Validation
3. Allow-list/Deny-list Check
4. Authentication/Authorization
5. Rate Limit Check
6. Dynamic Routing
7. Service Discovery
8. Protocol Conversion

API Gateways are deployed at various locations, so that a client makes request to the nearest API Gateway.

## Protocols

1. **Transmission Control Protocol (TCP):**
    - **Scenario:** Reliable, connection-oriented communication.
    - **Use Cases:** Web browsing, file transfer, email.

2. **User Datagram Protocol (UDP):**
    - **Scenario:** Unreliable, connectionless communication with lower overhead.
    - **Use Cases:** Real-time applications, multimedia streaming, online gaming.

3. **Hypertext Transfer Protocol (HTTP):**
    - **Scenario:** Used for transferring hypertext documents on the web.
    - **Use Cases:** Web browsing, RESTful APIs.

4. **Hypertext Transfer Protocol Secure (HTTPS):**
    - **Scenario:** Secure version of HTTP using encryption (SSL/TLS).
    - **Use Cases:** Secure web browsing, secure API communication.

5. **File Transfer Protocol (FTP):**
    - **Scenario:** Standard protocol for transferring files between systems.
    - **Use Cases:** File uploads/downloads, software distribution.

6. **Simple Mail Transfer Protocol (SMTP):**
    - **Scenario:** Sending and receiving email.
    - **Use Cases:** Email communication.

7. **Post Office Protocol (POP) and Internet Message Access Protocol (IMAP):**
    - **Scenario:** Retrieving emails from a mail server.
    - **Use Cases:** Email clients accessing mail servers.

8. **Domain Name System (DNS):**
    - **Scenario:** Resolving domain names to IP addresses.
    - **Use Cases:** Web browsing, email, any service relying on domain names.

9. **Dynamic Host Configuration Protocol (DHCP):**
    - **Scenario:** Automatically assigns IP addresses to devices on a network.
    - **Use Cases:** Network configuration in local networks.

10. **WebSocket:**
    - **Scenario:** Full-duplex communication over a single, long-lived connection.
    - **Use Cases:** Real-time applications, chat applications.

11. **Secure Shell (SSH):**
    - **Scenario:** Secure remote login and command execution.
    - **Use Cases:** Secure access to remote servers.

12. **Border Gateway Protocol (BGP):**
    - **Scenario:** Routing protocol for the internet.
    - **Use Cases:** Internet routing, inter-domain communication.

13. **Representational State Transfer (REST):**
    - **Scenario:** Architectural style for designing networked applications.
    - **Use Cases:** Web service communication, APIs.

14. **Message Queuing Telemetry Transport (MQTT):**
    - **Scenario:** Lightweight publish-subscribe messaging protocol.
    - **Use Cases:** Internet of Things (IoT), real-time communication.

15. **Extensible Messaging and Presence Protocol (XMPP):**
    - **Scenario:** Open-standard communication protocol for instant messaging.
    - **Use Cases:** Instant messaging, chat applications.

16. **Remote Procedure Call (RPC):**
    - **Scenario:** Invoking procedures or functions on a remote server.
    - **Use Cases:** Distributed systems, client-server communication.

17. **Real-Time Transport Protocol (RTP) and Real-Time Control Protocol (RTCP):**
    - **Scenario:** Used for real-time transmission of audio and video.
    - **Use Cases:** Video conferencing, live streaming.

18. **HTTP Live Streaming (HLS) and Dynamic Adaptive Streaming over HTTP (DASH):**
    - **Scenario:** Adaptive streaming protocols for delivering video content over HTTP.
    - **Use Cases:** Video on demand, Over-the-Top (OTT) services.

19. **Web Real-Time Communication (WebRTC):**
    - **Scenario:** Real-time communication for voice, video, and data directly in web browsers.
    - **Use Cases:** Online gaming, product tracking.

20. **File Transfer Protocol Secure (FTPS):**
    - **Scenario:** Secure file transfer protocol using SSL/TLS encryption.
    - **Use Cases:** Secure data backup, financial transactions.

21. **Simple Object Access Protocol (SOAP):**
    - **Scenario:** Protocol for exchanging structured or transactional information in enterprise services based on XML.
    - **Use Cases:** Enterprise integration, business applications.

22. **Message Queuing Telemetry Transport (MQTT):**
    - **Scenario:** Lightweight publish-subscribe messaging protocol.
    - **Use Cases:** Home automation, industrial IoT.

23. **Protocol Buffers (protobuf) or Google Remote Procedure Call (gRPC):**
    - **Scenario:** Binary serialization protocols for efficient data exchange between systems.
    - **Use Cases:** Microservices communication, language-agnostic communication.

24. **Bluetooth and Bluetooth Low Energy (BLE):**
    - **Scenario:** Wireless communication protocols for short-range connections between devices.
    - **Use Cases:** Wearable devices, home automation.

25. **Server Message Block (SMB):**
    - **Scenario:** Network file sharing protocol.
    - **Use Cases:** Network file sharing, remote access.

## Real-Life Examples

### Load Balancer

#### Nginx

##### Features

- Reverse proxy for HTTP, TCP, UDP.
- Load balancing with various algorithms.
- SSL termination and offloading.

##### Use Cases

- Distributing web traffic across multiple servers.
- Enhancing system availability and fault tolerance.

##### Pros

- Efficient load balancing.
- High-performance web server.

##### Cons

- Limited support for complex routing.

#### HAProxy

##### Features

- Layer 4 (TCP) and Layer 7 (HTTP) load balancing.
- SSL termination and offloading.
- Health checks and failover.

##### Use Cases

- Load balancing and distributing traffic.
- Improving security with SSL termination.

##### Pros

- Advanced load-balancing algorithms.
- High performance and low latency.

##### Cons

- Requires more configuration compared to simpler solutions.

### Key-Value Store

#### Redis

##### Features

- In-memory data storage.
- Support for various data structures.
- Persistence options for data durability.
##### Use Cases

- Caching frequently accessed data.
- Real-time analytics and counting.
##### Pros

- Fast data access with in-memory storage.
- Versatility in handling different data types.
##### Cons

- Limited storage capacity compared to some databases.

#### Cassandra

##### Features

- NoSQL, distributed, and highly scalable.
- Column-family data model.
- Tunable consistency levels.

##### Use Cases

- Handling large volumes of structured data.
- Time-series data and event logging.

##### Pros

- Horizontal scalability for massive datasets.
- No single point of failure.

##### Cons

- Complexity in data modeling compared to simpler databases.

#### etcd

##### Features

- Distributed key-value store with strong consistency.
- Support for transactions and leases.
- Watch feature for real-time updates.

##### Use Cases

- Configuration management in distributed systems.
- Service discovery and coordination.

##### Pros

- Strong consistency and distributed nature.
- Easy integration with Kubernetes for configuration.

##### Cons

- May have higher latency in some scenarios.

### Object Store

#### Amazon S3

##### Features

- Scalable and durable object storage.
- Supports static website hosting.
- Versioning and lifecycle policies.

##### Use Cases

- Storing and retrieving large objects (files, images).
- Building scalable data lakes.

##### Pros

- High scalability and durability.
- Pay-as-you-go pricing model.

##### Cons

- Slightly higher latency compared to block storage.

#### Google Cloud Storage

##### Features

- Object storage with global edge-caching.
- Versioning and access control.
- Integration with other Google Cloud services.

##### Use Cases

- Storing and serving large amounts of multimedia content.
- Backup and archival of data.

##### Pros

- Consistency and global distribution.
- Seamless integration within Google Cloud Platform.

##### Cons

- Cost considerations for egress traffic.

### Database

#### MySQL

##### Features

- ACID compliance for data integrity.
- Support for complex queries and transactions.
- Various storage engines (InnoDB, MyISAM).

##### Use Cases

- Managing structured data in applications.
- Ensuring data consistency and integrity.

##### Pros

- Reliability, consistency, and scalability.
- Support for complex queries.

##### Cons

- Scaling challenges for certain workloads.

##### PostgreSQL

##### Features

- Extensible and customizable with various data types.
- ACID compliance and support for complex queries.
- Replication and high availability options.

##### Use Cases

- Handling geospatial data.
- Complex data models and relationships.

##### Pros

- Flexibility and extensibility.
- Advanced indexing and query optimization.

##### Cons

- May require more resources compared to simpler databases.

#### MongoDB

##### Features

- NoSQL document-oriented database.
- Dynamic schema for flexible data models.
- Horizontal scalability and sharding.

##### Use Cases

- Storing and retrieving large volumes of unstructured data.
- Real-time applications with dynamic data models.

##### Pros

- Flexibility in handling diverse data types.
- Horizontal scalability for large datasets.

##### Cons

- May lack some ACID properties.

##### Cassandra

##### Features

- Distributed and decentralized architecture.
- High write throughput and scalability.
- No single point of failure.

##### Use Cases

- Time-series data and event logging.
- Scalable and highly available systems.

##### Pros

- High write performance and scalability.
- No single point of failure.

##### Cons

- Query language may be less expressive compared to SQL.

### Rate Limiter

#### Redis (Token Bucket Algorithm)

##### Features

- Throttling requests to prevent abuse.
- Configurable rate limits per user or IP.

##### Use Cases

- API rate limiting.
- Preventing brute force attacks.

##### Pros

- Simple and efficient implementation.
- Scalable for distributed systems.

##### Cons

- May require additional configuration for complex scenarios.

#### Google Guava Rate Limiter

##### Features

- Smooth rate limiting algorithm.
- Configurable and easy-to-use API.
- In-memory implementation.

##### Use Cases

- Rate limiting in Java applications.
- Controlling access to resources.

##### Pros

- Simple and lightweight implementation.
- Integration with Java applications.

##### Cons

- Limited to in-memory rate limiting.

### Caching

#### Redis (Distributed)

##### Features

- In-memory data storage with distributed architecture.
- Support for various data structures.
- Scalable for handling large volumes of requests.

##### Use Cases

- Caching frequently accessed data in distributed systems.
- Improving application performance.

##### Pros

- Fast data access due to in-memory storage.
- Scalable for large datasets.

##### Cons

- May have limited storage capacity compared to databases.

#### Memcached (Non-Distributed)

##### Features

- In-memory key-value store.
- Simple and lightweight caching solution.
- Support for basic data types.

##### Use Cases

- Caching small datasets in a single-node environment.
- Improving application performance locally.

##### Pros

- Low latency for local access.
- Simplicity and ease of use.

##### Cons

- Limited scalability compared to distributed caches.

### Monitoring Systems

#### Prometheus

##### Features

- Time-series data collection and monitoring.
- Alerting based on defined thresholds.
- Pull-based model for data collection.

##### Use Cases

- Monitoring system performance and health.
- Alerting for anomalies and issues.

##### Pros

- Scalable for large-scale systems.
- Dynamic querying and alerting.

##### Cons

- Learning curve for complex setups.

#### Grafana

##### Features

- Visualization and analytics of metrics.
- Customizable dashboards.
- Integration with various data sources.

##### Use Cases

- Creating interactive and informative dashboards.
- Visualizing metrics from different sources.

##### Pros

- Extensive visualization options.
- Integration with multiple data sources.

##### Cons

- Setup and configuration may require some effort.

### Message Queue

#### Apache Kafka (Distributed)

##### Features

- Distributed message queuing and streaming platform.
- Fault-tolerant and scalable architecture.
- Pub/Sub messaging patterns.

##### Use Cases

- Decoupling components in a distributed system.
- Real-time event streaming and processing.

##### Pros

- High throughput and low-latency messaging.
- Scalable and fault-tolerant.

##### Cons

- Configuration and maintenance overhead.

#### RabbitMQ (Non-Distributed)

##### Features

- Message queuing with support for multiple protocols.
- Lightweight and easy-to-use.
- Highly available configurations.

##### Use Cases

- Lightweight message queuing in non-distributed scenarios.
- Task distribution in a small-scale system.

##### Pros

- Simplicity and low-latency communication.
- Supports various messaging patterns.

##### Cons

- Limited to single-node scenarios.

#### Redis with Pub/Sub (Non-Distributed)

##### Features

- In-memory message queuing within a single node.
- Publish/Subscribe messaging pattern.

##### Use Cases

- Lightweight message queuing in non-distributed scenarios.
- Real-time communication within a single node.

##### Pros

- Simplicity and low-latency communication.
- Integration with caching capabilities.

##### Cons

- Limited to single-node scenarios.

### Distributed Unique ID Generator

#### Snowflake

##### Features

- Distributed and scalable unique ID generation.
- 64-bit integer format with timestamp and node information.
- Avoids collisions in distributed environments.

##### Use Cases

- Unique ID generation in distributed databases.
- Preventing ID collisions in microservices architecture.

##### Pros

- Scalability and uniqueness.
- Suitable for distributed systems.

##### Cons

- Dependency on a central authority for unique ID generation.

#### FlakeID

##### Features

- Decentralized unique ID generation.
- Inspired by Snowflake but without a central authority.
- Uses timestamp, node ID, and sequence number.

##### Use Cases

- Generating unique IDs in decentralized systems.
- Avoiding central authority dependency.

##### Pros

- Decentralized architecture.
- Scalable and suitable for distributed systems.

##### Cons

- Implementation may vary across platforms.

### Distributed Search System

#### Elasticsearch

##### Features

- Full-text search and analytics.
- Distributed indexing and querying.
- Real-time search results.

##### Use Cases

- Building search functionality in applications.
- Analyzing and searching large datasets.

##### Pros

- Fast and efficient full-text search.
- Scalable for large volumes of data.

##### Cons

- Learning curve for complex queries and configuration.

#### Apache Solr

##### Features

- Powerful and flexible search platform.
- Distributed search capabilities.
- Support for faceted search.

##### Use Cases

- Implementing search features in web applications.
- Indexing and searching large volumes of textual data.

##### Pros

- Advanced search capabilities.
- Scalable architecture for distributed setups.

##### Cons

- Configuration complexity for specific use cases.

### Distributed Logging System

#### ELK Stack (Elasticsearch, Logstash, Kibana)

##### Features

- Centralized logging and log aggregation.
- Real-time log monitoring and visualization.
- Powerful search and filtering capabilities.

##### Use Cases

- Monitoring and troubleshooting distributed systems.
- Analyzing application and system logs.

##### Pros

- Centralized log storage and analysis.
- Real-time visualization of log data.

##### Cons

- Infrastructure and maintenance overhead.

#### Fluentd

##### Features

- Log forwarding and aggregation.
- Lightweight and easy-to-use.
- Support for various log formats and sources.

##### Use Cases

- Centralized logging in microservices architecture.
- Aggregating logs from multiple sources.

##### Pros

- Lightweight and low resource usage.
- Fluent configuration and extensibility.

##### Cons

- May lack some advanced analytics features.

### Distributed Task Scheduler

#### Apache Airflow

##### Features

- Workflow management and scheduling.
- Parallel and distributed task execution.
- Dynamic scheduling and re-try mechanisms.

##### Use Cases

- Automating and scheduling complex workflows.
- Parallelizing and distributing tasks in a system.

##### Pros

- Scalable task execution.
- Dynamic scheduling and re-try mechanisms.

##### Cons

- Configuration complexity for complex workflows.

#### Celery (with distributed task queues)

##### Features

- Distributed task queuing and execution.
- Support for various message brokers.
- Task prioritization and result storage.

##### Use Cases

- Asynchronous task execution in distributed systems.
- Background job processing in web applications.

##### Pros

- Scalable and fault-tolerant task execution.
- Integration with multiple message brokers.

##### Cons

- Requires setup and configuration of message broker.

### Content Delivery Network (CDN)

#### Akamai

##### Features

- Global content distribution for faster access.
- DDoS protection and security features.
- Edge caching for static and dynamic content.

##### Use Cases

- Accelerating content delivery for websites.
- Enhancing performance for media streaming.

##### Pros

- Reduced latency through distributed edge locations.
- DDoS protection and improved reliability.

##### Cons

- Cost considerations for large-scale usage.

#### Cloudflare

##### Features

- Global network for content delivery and security.
- Caching, load balancing, and WAF capabilities.
- DDoS protection and SSL termination.

##### Use Cases

- Accelerating and securing web applications.
- Protecting against DDoS attacks.

##### Pros

- Wide network coverage and fast content delivery.
- Security features for protecting web applications.

##### Cons

- Costs may vary based on usage and additional features.

### Geospatial Indexing

#### PostGIS (PostgreSQL with GIS extension)

##### Features

- Geospatial indexing and querying.
- Support for various geographic objects and functions.
- Integration with PostgreSQL for relational capabilities.

##### Use Cases

- Spatial data storage and retrieval in PostgreSQL.
- Geospatial analysis and queries in GIS applications.

##### Pros

- Robust support for geospatial data types.
- Integration with PostgreSQL, a powerful relational database.
- Extensive set of geospatial functions.

##### Cons

- May require additional configuration for complex use cases.
- Learning curve for users new to GIS databases.

#### MongoDB with GeoJSON and Geohash

##### Features

- Geospatial indexing with GeoJSON and Geohashes.
- Support for efficient spatial queries.
- Flexible data model with dynamic schemas.

##### Use Cases

- Location-based applications with dynamic data.
- Spatial indexing for complex datasets.

##### Pros

- Horizontal scalability for large datasets.
- Rich querying and indexing capabilities.

##### Cons

- May require additional configuration for complex use cases.


