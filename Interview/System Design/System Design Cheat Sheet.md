---
author: Arihant Bedagkar
title: system-design-cheat-sheet
created on: 06-01-2024, 09:33 PM
tags:
  - system_design
  - cheat_sheet
---
## Standard Problems

### General System Design

- [Design a web crawler](System%20Design%20Cheat%20Sheet#Design%20a%20Web%20Crawler)
- Design a rate limiter
- Design a cache system
- Design a load balancer
- Design a notification system

### Scalability

- Design a scalable service

### Database Design

- Design a key-value store (Cassandra, etcd)
- Design a scalable consistent database system

### Distributed Systems

- Design unique ID generator in distributed system
- Design a distributed task scheduler
- Design a consistent hashing
- Design a distributed counter
- Design a distributed message queue
- Design a distributed job queue
- Design a distributed transaction system
- Design a distributed logging system

### Video Streaming Services

- [Design video streaming service (YouTube, Netflix, Hulu)](System%20Design%20Cheat%20Sheet#Design%20a%20Video%20Streaming%20Service)
- Design real-time video streaming service (Zoom, Skype)
- Design live video streaming service (Twitch, Podcast)

### Audio Streaming Services

- Design audio streaming service (Spotify, Apple Music, YouTube Music)
- Design live audio streaming service (Podcast)

### Social Networks

- Design media-based social network (Facebook, Snapchat)
- Design a location-based social network (Tinder)

### Messaging Service

- Design a feed system (Instagram, Reddit, Twitter, StackOverflow)
- Design a chat system (WhatsApp, Telegram, WeChat, Line)

### Search Engines

- Design a search engine
- Design a recommendation system
- Design an autocomplete system

### Content Processing

- [Design a URL shortening service (Bitly, TinyURL)](System%20Design%20Cheat%20Sheet#Design%20a%20URL%20Shortening%20Service)
- Design distributed file system (Google Drive, Hadoop, S3)
- Design collaborative editing service (Google Docs)
- [Design text storage system (Pastebin)](System%20Design%20Cheat%20Sheet#Design%20a%20Text%20Storage%20Service)

### Real-time Service

- Design a real-time gaming service
- Design a real-time analytics service

### Online Ordering/Booking Service

- Design a reservation service (Airbnb, Booking.com)
- Design a product ordering service (Amazon, Flipkart)
- Design a food ordering service (DoorDash, Swiggy, Zomato)
- Design a location-based service (Uber, Google Maps)

### Transactional Service

- Design a payment gateway service (Stripe, PayPal)
- Design a stock exchange service (Zerodha, Coinbase)

### Miscellaneous:

- Design a parking lot management system
- Design an elevator control system

### General System Design

#### 1. Design a Web Crawler:

- **Requirements:** Efficiently crawl and index web pages.
- **Read-heavy or Write-heavy:** Both for downloading and analyzing web pages.
- **Type of Database Used:** Typically, a distributed storage system like Apache HBase for storing URLs and metadata.
- **Microservices:** Microservices for crawling, parsing, and storing data.

#### 2. Design a Rate Limiter:

- **Requirements:** Limit requests to prevent abuse and ensure fair usage.
- **Read-heavy or Write-heavy:** Write-heavy for updating request counters.
- **Type of Database Used:** Use a fast, in-memory data store like Redis for quick access to request counters.
- **Microservices:** Single or multiple microservices implementing rate limiting logic.

#### 3. Design a Cache System:

- **Requirements:** Efficiently store and retrieve frequently accessed data.
- **Read-heavy or Write-heavy:** Both, depending on cache eviction and updates.
- **Type of Database Used:** In-memory caching system like Memcached or Redis.
- **Microservices:** Microservices can use a shared cache or maintain their own caches.

#### 4. Design a Load Balancer:

- **Requirements:** Distribute incoming traffic among multiple servers for scalability and availability.
- **Read-heavy or Write-heavy:** Both, depending on the traffic distribution.
- **Type of Database Used:** Typically, a configuration database for server health checks.
- **Microservices:** Load balancing logic in a dedicated microservice.

#### 5. Design a Notification System:

- **Requirements:** Deliver real-time notifications to users.
- **Read-heavy or Write-heavy:** Write-heavy for storing and delivering messages.
- **Type of Database Used:** Relational database for storing user preferences and message status.
- **Microservices:** Microservices for message generation, delivery, and tracking.

### Scalability

#### 6. Design a Scalable Service:

- **Requirements:** Handle a growing number of users and requests.
- **Read-heavy or Write-heavy:** Depends on the service, could be both.
- **Type of Database Used:** Distributed databases like Cassandra for scalability.
- **Microservices:** Microservices for different functionalities, enabling horizontal scaling.

### Database Design

#### 7. Design a Key-Value Store (Cassandra, etcd):

- **Requirements:** Fast key-based data retrieval, scalability.
- **Read-heavy or Write-heavy:** Depends on use case; can be both.
- **Type of Database Used:** Key-value stores like Cassandra or etcd.
- **Microservices:** Microservices for CRUD operations and data retrieval.

#### 8. Design a Scalable Consistent Database System:

- **Requirements:** Consistency, scalability, fault tolerance.
- **Read-heavy or Write-heavy:** Balanced for both.
- **Type of Database Used:** NewSQL databases like Google Spanner.
- **Microservices:** Microservices for different aspects of data management.

### Distributed Systems

#### 9. Design Unique ID Generator in Distributed System:

- **Requirements:** Generate unique IDs across distributed components.
- **Read-heavy or Write-heavy:** Write-heavy during ID generation.
- **Type of Database Used:** NoSQL database for storing state information.
- **Microservices:** A microservice responsible for generating unique IDs.

#### 10. Design a Distributed Task Scheduler:

- **Requirements:** Distribute and schedule tasks across multiple nodes.
- **Read-heavy or Write-heavy:** Depends on the frequency of task scheduling.
- **Type of Database Used:** Task queue with a persistent storage backend.
- **Microservices:** Microservices for task scheduling, execution, and monitoring.

#### 11. Design Consistent Hashing:

- **Requirements:** Efficiently distribute data across nodes with minimal reshuffling.
- **Read-heavy or Write-heavy:** Depends on the data distribution pattern.
- **Type of Database Used:** NoSQL databases utilizing consistent hashing.
- **Microservices:** Microservices for data partitioning and routing.

#### 12. Design a Distributed Counter:

- **Requirements:** Increment and retrieve counters across distributed systems.
- **Read-heavy or Write-heavy:** Both, depending on counter updates and retrievals.
- **Type of Database Used:** Distributed databases supporting atomic increments.
- **Microservices:** Microservices managing counters and providing APIs.

#### 13. Design a Distributed Message Queue:

- **Requirements:** Efficiently pass messages between distributed components.
- **Read-heavy or Write-heavy:** Write-heavy for message production.
- **Type of Database Used:** NoSQL or distributed storage for message persistence.
- **Microservices:** Microservices for message production, consumption, and acknowledgment.

#### 14. Design a Distributed Job Queue:

- **Requirements:** Queue and process jobs efficiently across distributed nodes.
- **Read-heavy or Write-heavy:** Depends on job submission and retrieval frequency.
- **Type of Database Used:** Task queue with a persistent storage backend.
- **Microservices:** Microservices for job submission, processing, and monitoring.

#### 15. Design a Distributed Transaction System:

- **Requirements:** Ensure ACID properties in a distributed environment.
- **Read-heavy or Write-heavy:** Both, depending on the transaction type.
- **Type of Database Used:** Distributed databases supporting distributed transactions.
- **Microservices:** Microservices coordinating transactions and maintaining consistency.

#### 16. Design a Distributed Logging System:

- **Requirements:** Collect and store logs from multiple distributed components.
- **Read-heavy or Write-heavy:** Write-heavy during log ingestion.
- **Type of Database Used:** Distributed storage optimized for write-heavy workloads.
- **Microservices:** Microservices for log generation, aggregation, and storage.

### Video Streaming Services

#### 17. Design Video Streaming Service (YouTube, Netflix, Hulu):

- **Requirements:** Stream videos efficiently, support multiple resolutions, handle concurrent users.
- **Read-heavy or Write-heavy:** Read-heavy for video streaming.
- **Type of Database Used:** Content Delivery Network (CDN) for video storage and retrieval.
- **Microservices:** Microservices for video encoding, storage, and delivery.

#### 18. Design Real-time Video Streaming Service (Zoom, Skype):

- **Requirements:** Low-latency, real-time video streaming for conferencing.
- **Read-heavy or Write-heavy:** Read-heavy for real-time video delivery.
- **Type of Database Used:** CDN for video storage, possibly with transcoding.
- **Microservices:** Microservices for real-time video encoding, streaming, and user management.

#### 19. Design Live Video Streaming Service (Twitch, Podcast):

- **Requirements:** Stream live video content with low latency.
- **Read-heavy or Write-heavy:** Read-heavy during live streaming.
- **Type of Database Used:** CDN for live video storage and delivery.
- **Microservices:** Microservices for live streaming, chat, and content moderation.

### Audio Streaming Services

#### 20. Design Audio Streaming Service (Spotify, Apple Music, YouTube Music):

- **Requirements:** Stream audio efficiently, support playlists, handle concurrent users.
- **Read-heavy or Write-heavy:** Read-heavy for audio streaming.
- **Type of Database Used:** CDN for audio storage and retrieval.
- **Microservices:** Microservices for audio encoding, storage, and delivery.

#### 21. Design Live Audio Streaming Service (Podcast):

- **Requirements:** Stream live audio content with low latency.
- **Read-heavy or Write-heavy:** Read-heavy during live streaming.
- **Type of Database Used:** CDN for live audio storage and delivery.
- **Microservices:** Microservices for live streaming, chat, and content moderation.

### Social Networks

#### 22. Design Media-based Social Network (Facebook, Snapchat):

- **Requirements:** Share and interact with multimedia content, social connections.
- **Read-heavy or Write-heavy:** Read-heavy for content consumption and interactions.
- **Type of Database Used:** NoSQL databases for scalable data storage.
- **Microservices:** Microservices for user management, content delivery, and social interactions.

#### 23. Design a Location-based Social Network (Tinder):

- **Requirements:** Match users based on location and preferences.
- **Read-heavy or Write-heavy:** Read-heavy for user matching and browsing.
- **Type of Database Used:** NoSQL databases for efficient query processing.
- **Microservices:** Microservices for user profiles, location services, and matching algorithms.

### Messaging Service

#### 24. Design Feed System (Instagram, Reddit, Twitter, StackOverflow):

- **Requirements:** Display user-generated content in a chronological or personalized feed.
- **Read-heavy or Write-heavy:** Read-heavy for displaying feeds.
- **Type of Database Used:** NoSQL databases for fast data retrieval.
- **Microservices:** Microservices for content aggregation, ranking, and delivery.

#### 25. Design Chat System (WhatsApp, Telegram, WeChat, Line):

- **Requirements:** Real-time chat, multimedia sharing, group chats.
- **Read-heavy or Write-heavy:** Both, depending on the frequency of messages.
- **Type of Database Used:** NoSQL databases for chat message storage.
- **Microservices:** Microservices for message delivery, user presence, and multimedia handling.

### Search Engines

#### 26. Design a Search Engine:

- **Requirements:** Index and retrieve documents efficiently based on user queries.
- **Read-heavy or Write-heavy:** Read-heavy for search queries.
- **Type of Database Used:** Indexing and caching systems for fast retrieval.
- **Microservices:** Microservices for crawling, indexing, and search query processing.

#### 27. Design a Recommendation System:

- **Requirements:** Analyze user behavior to provide personalized recommendations.
- **Read-heavy or Write-heavy:** Read-heavy for processing user history.
- **Type of Database Used:** NoSQL databases for storing user preferences.
- **Microservices:** Microservices for recommendation algorithms and content delivery.

#### 28. Design an Autocomplete System:

- **Requirements:** Provide real-time suggestions as users type queries.
- **Read-heavy or Write-heavy:** Read-heavy for autocomplete suggestions.
- **Type of Database Used:** In-memory data structures for fast retrieval.
- **Microservices:** Microservices for query analysis and suggestion generation.

### Content Processing

#### 29. Design a URL Shortening Service (Bitly, TinyURL):

- **Requirements:** Shorten and redirect URLs efficiently.
- **Read-heavy or Write-heavy:** Write-heavy during URL shortening.
- **Type of Database Used:** Relational databases for storing short-to-long URL mappings.
- **Microservices:** Microservices for URL shortening, redirection, and analytics.

#### 30. Design Distributed File System (Google Drive, Hadoop, S3):

- **Requirements:** Store and retrieve files across distributed nodes.
- **Read-heavy or Write-heavy:** Depends on file access patterns.
- **Type of Database Used:** Distributed file systems like HDFS or cloud storage like AWS S3.
- **Microservices:** Microservices for file storage, retrieval, and synchronization.

#### 31. Design Collaborative Editing Service (Google Docs):

- **Requirements:** Enable real-time collaboration on documents.
- **Read-heavy or Write-heavy:** Both, depending on editing and viewing.
- **Type of Database Used:** Operational Transformation (OT) or Conflict-Free Replicated Data Types (CRDT) for collaborative editing.
- **Microservices:** Microservices for document storage, synchronization, and real-time editing.

#### 32. Design Text Storage System (Pastebin):

- **Requirements:** Store and share plain text or code snippets.
- **Read-heavy or Write-heavy:** Both, depending on content creation and viewing.
- **Type of Database Used:** Relational databases for text storage.
- **Microservices:** Microservices for text creation, retrieval, and expiration management.

### Real-time Service

#### 33. Design a Real-time Gaming Service:

- **Requirements:** Low-latency, real-time interactions for online multiplayer games.
- **Read-heavy or Write-heavy:** Both, depending on game events.
- **Type of Database Used:** In-memory databases for fast access to game state.
- **Microservices:** Microservices for game logic, player management, and real-time communication.

#### 34. Design a Real-time Analytics Service:

- **Requirements:** Process and visualize real-time data for analytics.
- **Read-heavy or Write-heavy:** Read-heavy for analytics queries.
- **Type of Database Used:** In-memory or columnar databases for fast analytics.
- **Microservices:** Microservices for data ingestion, processing, and visualization.

### Online Ordering/Booking Service

#### 35. Design a Reservation Service (Airbnb, Booking.com):

- **Requirements:** Allow users to reserve accommodations.
- **Read-heavy or Write-heavy:** Both, depending on booking and browsing.
- **Type of Database Used:** Relational databases for transactional consistency.
- **Microservices:** Microservices for property management, booking, and user profiles.

#### 36. Design a Product Ordering Service (Amazon, Flipkart):

- **Requirements:** Allow users to order and track products.
- **Read-heavy or Write-heavy:** Both, depending on ordering and browsing.
- **Type of Database Used:** Distributed databases for scalability.
- **Microservices:** Microservices for product catalog, order management, and user accounts.

#### 37. Design a Food Ordering Service (DoorDash, Swiggy, Zomato):

- **Requirements:** Allow users to order food from restaurants.
- **Read-heavy or Write-heavy:** Both, depending on ordering and browsing.
- **Type of Database Used:** Distributed databases for scalability.
- **Microservices:** Microservices for restaurant management, order processing, and delivery tracking.

#### 38. Design a Location-based Service (Uber, Google Maps):

- **Requirements:** Match users with nearby services or locations.
- **Read-heavy or Write-heavy:** Both, depending on service requests and navigation.
- **Type of Database Used:** Spatial databases for efficient location-based queries.
- **Microservices:** Microservices for user tracking, ride management, and navigation.

### Transactional Service

#### 39. Design a Payment Gateway Service (Stripe, PayPal):

- **Requirements:** Process secure online payments.
- **Read-heavy or Write-heavy:** Both, depending on payment transactions.
- **Type of Database Used:** Relational databases for transactional consistency.
- **Microservices:** Microservices for payment processing, fraud detection, and user accounts.

#### 40. Design a Stock Exchange Service (Zerodha, Coinbase):

- **Requirements:** Facilitate buying and selling of financial instruments.
- **Read-heavy or Write-heavy:** Both, depending on trading activity.
- **Type of Database Used:** In-memory databases for low-latency access to market data.
- **Microservices:** Microservices for order matching, trade execution, and market data dissemination.

## Design a Web Crawler

## Design a Video Streaming Service

### Requirements

- Users can post videos
- Users can watch videos
- Users can comment on videos
- Users can search for video titles

Aggregating view count is similar to aggregating clicks on a shortened URL which falls under analytics.

### Capacity Estimates

- $1$ billion users
- On average, a video has $100$ k views
- On average, a video is $100$ MB in size
- $1$ million videos posted per day

**Storage:** $100$ MB $\cdot$ $1$ million videos/day $\cdot$ $365$ days/year $\approx$ $40$ PB/year

### Video Streaming and Chunking

- Need to support multiple devices (dynamic encoding)
- Need to support multiple network speeds (dynamic quality)

To support switching between multiple resolutions/encodings, we need to make multiple copies of each video.
Each video is split into chunks and we have all these chunks in various resolutions/encodings.

Splitting videos into entire separate files is bad:
video_1080p.mp4
video_720p.mp4

Splitting video chunks is good:
video_1080p_1.mp4, video_1080p_2.mp4, ...
video_720p_1.mp4, video_720p_2.mp4, ...

### Chunking Advantages

- Parallel uploads from client to object store
- Lower barrier to starting video playback
- Grab next chunk to play based on the current network speed

### Database Model

- **Subscribers:**

| user_id | subscribed_to |
| ------- | ------------- |
| int     | int           |

**user_id:** Index and Partition

Use Change Data Capture (CDC) to derive how many subscribers a given user has.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TB
	id1[(Subscribers)]
	id2>Kafka]
	id3[(Flink)]

	id1 --shard on <code>subscribed_to</code>--> id2 --"(user_10: [user_3, user_6, user_8])"--> id3
```

- **Users:**

| user_id | email  | password_hash | ... |
| ------- | ------ | ------------- | --- |
| int     | string | string        |     |

**user_id:** Index and Partition

- **Videos:**

| user_id | video_id | video_title | video_description | uploaded_on | ... |
| ------- | -------- | ----------- | ----------------- | ----------- | --- |
| int     | int      | string      | string            | timestamp   |     |

**user_id:** Partition
**user_id + video_id + uploaded_on:** Index and Sort Key

- **Comments:**

| video_id | user_id | comment | posted_on | ... |
| -------- | ------- | ------- | --------- | --- |
| int      | int     | string  | timestamp |     |

**video_id:** Partition
**video_id + timestamp:** Index and Sort Key

- **Video Chunks:**

| video_id | chunk_id | resolution | encoding | hash   | url    | ... |
| -------- | -------- | ---------- | -------- | ------ | ------ | --- |
| int      | int      | int        | string   | string | string |     |

**video_id:** Partition
**video_id + chunk_id + resolution/encoding:** Index and Sort Key

### Database Choices

**Read-heavy:** We have $1000$ times more reads than writes

A database with **B-Tree Index** should be the choice as we don't have to check multiple SSTables for data in case of an **LSM-Tree Index**.

**MySQL** would suffice for videos with less comments. But for popular videos with lots of comments, we can opt for **Cassandra**.

But again, we can face write conflict issues for comments (editing comments or comments with replies), then Cassandra would be problematic and we would need to handle write conflict scenarios.

### Video Uploading

- Uploads are very infrequent
- For each chunk we need to store multiple copies of it (resolution and encoding wise)

Transcoding a video takes time, so let's do this asynchronously to boost server performance. We can do this by putting events in the queue/broker and process it in the background.

An in-memory message broker like **RabbitMQ** or **Amazon SQS** is suitable here, because we don't care about the message ordering and we can have multiple consumers (**Kafka** would have been a preferred choice in that case).

We can use **Round Robin Algorithm** with message broker to process video transcoding.

We can also use **Write Ahead Log (WAL)** and **Replication** to ensure that each event gets processed at least once.

Broker contains **chunk_id + url** and not the actual chunk. The actual chunk can be stored in
- **Hadoop Distributed File Store (HDFS)**: Great data locality by processing nodes in same cluster where nodes are stored. Costly.
- **Amazon S3 (prefer)**: Slower due to number of network calls. Cheaper and easier.

### Flow

1. Put the chunks in the **S3**.
2. Enqueue the chunk metadata (**chunk_id + url**) in **RabbitMQ**.
3. Upload video metadata event to **Kafka** (`{video_id: 10, chunks: 3}`).
4. Events from **Kafka** are emitted to **Flink**.
5. One of the processor is going to pick the event from **RabbitMQ** and corresponding chunk from **S3** and transcode it.
6. Once the chunk is transcoded, the processor is going to delete the event from **RabbitMQ** and forward the chunk metadata to **Kafka**.
7. **Kafka** emits the corresponding chunk based on the **video_id** to the **Flink**.
8. Once all the chunks for a given video gets processed and reflected in **Flink**, the video is good to go downstream.

**Note:** All the events are idempotent, so if any of the event fails at any point, then it will eventually gets processed at least once.

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart LR
	id1[Client]
	id2[(S3)]
	id3>RabbitMQ]
	id4[Processors]
	id5>Kafka Queue 1]
	id6>"Kafka Queue 2 (sharded on <code>video_id</code>)"]
	id7[(Flink)]

	id1 --chunks--> id2
	id1 --chunk metadata--> id3
	id1 --video metadata--> id5
	id4 --get chunk--> id2
	id4 --chunk processed--> id6
	id4 <--get event/delete event--> id3
	id6 --chunk processed--> id7
	id5 --video processed--> id7
```

### Video Searching

Tokenizing the important words in a video title and description and assigning a **video_id** to it.

We can use **Elastic Search** for faster responses.

### Architecture Diagram

![[Design video streaming service.png]]

## Design a URL Shortening Service

### Requirements

- User can generate unique short URL per long URL
- User can view the count of clicks for each short URL
- User can visit the short URL to get redirected to long URL

### Capacity Estimates

- For a short URL, average clicks are $10$ k clicks and popular URLs have $1$ million clicks per day
- $1$ trillion short URLs

Read-heavy

### Assigning URLs - Replication

We want to try to maximize our write throughput. Hence, we cannot use multi-leader/leaderless replication (rules out Cassandra, Scylla, Riak databases). We must use **Single Leader Replication**.

For example, if user A shortens the URL $x$ to URL $y$ and concurrently user B also shortens the URL $z$ to URL $y$, before the write to database could happen indicating that $x$ has already been shortened to $y$. Then this is a problem.

### Assigning URLs - Caching

We can speed up our writes by using **Write Back** caching. But this also poses the same problem we faced earlier.

### Assigning URLs - Partitioning

Partitioning can split a lot of data to speed up reads and writes by reducing load on every node.
In case of hash collision, we can use probing which stays local to one DB.
Make use of consistent hashing to improve failover scenario.

### Database Model

| short_url | long_url | user_id | created_on | expires_on | clicks | ... |
| --------- | -------- | ------- | ---------- | ---------- | ------ | --- |
| string    | string   | int     | timestamp  | timestamp  | int    |     |

**short_url:** Index and Sort Key

1. **Predicate Query/Locking:** Before inserting into database, search for presence of short URL (this would cost $O(\log(n))$ time considering we have **short_url** as sort key)
2. **Materializing Conflicts:** Prepopulate every possible row in the database so that they do exists to put a lock on. $2$ trillion rows $\cdot$ $1$ byte/character $\cdot$ $8$ characters $\approx$ $16$ TB, which is not that much for a one-time write operation.

### Database Choices

We don't need to perform range queries so a hash index would be super fast, but we're storing $10$ PB of data so probably too expensive for in-memory DB. So, we need to go with on-disk indexes.

We have two options:
- **LSM Tree + SSTables:** better for write-heavy as writing in-memory on LSM tree and flush on SSTables later.
- **B-Tree (prefer):** better for read-heavy as writing to disk is bit slow but reading is super fast.

Requirements so far:
- Single Leader Replication
- Partitioned
- B-Tree based Indexing

We can go with a relational **MySQL** (prefer) database or a NoSQL **MongoDB** database.

## Design a Text Storage Service

### Requirements

- User can generate paste URL
- User can view the number of visits for each paste URL
- User can visit the paste URL to view the contents

### Capacity Estimates

- For a paste URL, average visits are $10$ k visits and popular URLs have $1$ million visits per day
- $1$ billion paste URLs
- For a paste, average size is $1$ KB

**Storage:** $1$ billion $\cdot$ $1$ KB/paste $\cdot$ $10$ k pastes/day $\cdot$ $365$ days/year $\approx$ $4$ EB/year
Read-heavy

