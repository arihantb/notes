---
author: Arihant Bedagkar
title: design-reddit
created on: 04-12-2023, 08:53 PM
tags:
  - system_design
  - reddit
---
## Requirements

The requirements highlighted in red are important and must be asked.

### Functional Requirements

- **<span style="color:red">User Authentication</span>**:
	- Users should be able to create accounts, log in and log out securely.
	- Password recovery and account management functionalities.
- **<span style="color:red">Content Submission</span>:**
	- Users can submit text posts, links, images and videos.
	- Ability to attach media files to post.
- **<span style="color:red">Voting System</span>:**
	- Users can upvote or downvote posts and comments.
	- Displaying posts/comments sorted by popularity.
- **<span style="color:red">Commenting System</span>:**
	- Users can comment on the posts.
	- Nested comments are organized into threads.
- **Subreddit Management:**
	- Users can create, subscribe and unsubscribe from subreddits.
	- Moderation tools for subreddit owners to manage content and its users.
- **<span style="color:red">Search System</span>:**
	- Efficient search feature for finding posts, subreddits and users.
	- Advanced searching filters (e.g. by date, popularity).
- **User Profiles:**
	- View profiles of other users.
	- Customization options for the profile of currently logged in user.
- **<span style="color:red">Notification System</span>:**
	- Real-time notifications for new messages, replies or mentions.
	- Email notifications if subscribed.
- **Recommendation System:**
	- Personalized content recommendations based on the user preferences.
	- Trending and popular posts suggestions.

### Non-Functional Requirements

- **<span style="color:red">Scalability</span>:**
	- The system should handle a large number of concurrent users and scale horizontally.
- **<span style="color:red">Performance</span>:**
	- Low-latency response times for actions like submitting posts, upvoting and leading content.
- **<span style="color:red">Reliability</span>:**
	- High availability with minimal downtime for routine maintenance.
	- Automated backups and data recovery mechanisms.
- **<span style="color:red">Security</span>:**
	- Secure user authentication and authorization.
	- Encryption for sensitive data in transit and at rest.
- **Maintainability:**
	- Codebase organized for modularity and easy maintenance.
	- Version control and documentation for future development.
- **Monitoring and Logging:**
	- Comprehensive logging for debugging and monitoring.
	- Regular audits for security and performance.
- **Compatibility:**
	- Cross-browser and cross-device compatibility.
- **User Experience:**
	- Intuitive and responsive user interface design.
	- Accessibility features for low-abled users.

## Back-of-the-Envelope Calculations

### Traffic Estimate

- Assume $100$ million MAU (Monthly Active Users).
- On average, a user visits the homepage $10$ times a day.

**Traffic per Day:** $100$  million users $\cdot$ $10$ visits/user/day $=$ $1$ billion visits/day.

### Database Size Estimate

- Assume each user has an average of $100$ posts, and each post has $100$ comments.
- Assume $50$% of the posts are text and the rest are multimedia.
- Assume each text post to be of size $1$ KB in content and each multimedia post to be of size $1$ MB, whereas the average comment content size to be $1$ KB.

**Total Database Size per User:** ($50$  posts $\cdot$ $1$ KB) $+$ ($50$ posts $\cdot$ $1$ MB) $+$ ($100$ comments $\cdot$ $1$ KB) $\approx$ $50$  MB/user.

**Total Database Size:** $100$ million users $\cdot$ $50$ MB/user $=$ $5$  PB.

### Caching

- Assume the top $10$% of posts are hot and frequently accessed.
- Average size of posts is $500$ KB considering $50$% posts are text.

**Estimated Cached Data:** $1$ billion visits/day $\cdot$ $2$ posts/visits $\cdot$ $500$ KB/post $=$ $1$ PB/day

#### 4. **Bandwidth Estimate:**

- Assume homepage displays $20$ posts per page.
- Average size of posts is $500$ KB considering $50$% posts are text.

**Daily Bandwidth:** $1$ billion visits/day $\cdot$ $500$ KB/post * $20$ posts/visit $=$ $10$ PB/day

#### 5. **Load Balancing:**

- Assume each server can handle $100$ visits/second.
- Average request processing time: $50$ milliseconds.

**Required Servers:** $1$ billion visits/day / ($100$ visits/second/server $\cdot$ $3600$ seconds/hour $\cdot$ $24$ hours/day) $\approx$ $120$ servers.

**Average Latency:** $50$ milliseconds/visit.

## High-Level Design

### Components

1. **Client (Web Browser or Mobile App):**
    - Represents the end-user interface that interacts with the Reddit application.

2. **Domain Name System (DNS):**
    - Translates human-readable domain names into IP addresses, facilitating the routing of client requests to the appropriate entry points.

3. **Load Balancer (Client-Side):**
    - Distributes incoming client requests across multiple instances of the API Gateway, improving availability and reliability.

4. **API Gateway:**
    - Acts as an entry point for client requests, routing them to the appropriate microservices and handling tasks such as authentication and authorization.

5. **Load Balancer (Microservices):**
    - Distributes requests from the API Gateway to multiple instances of each microservice, ensuring even distribution of traffic and enhancing fault tolerance.

6. **Web Servers (Frontend):**
    - Serve static content, handle user requests, and may utilize a load balancer for distribution. Responsible for rendering the Reddit frontend.

7. **User Service:**
    - Manages user authentication, authorization, and user profiles.

8. **Post Service:**
    - Handles post creation, retrieval, and management. Manages multimedia content associated with posts.

9. **Ranking Service:**
    - Manages post ranking, hot posts and posts upvotes and downvotes.

10. **Feed Service:**
    - Manages the creation and management of feed, associating posts with relevant feed.

11. **Notification Service:**
    - Sends notifications for new posts, comments, or other relevant activities. Manages user notification preferences.

12. **Cache:**
    - Caches frequently accessed data, such as hot posts or user profiles, to improve performance. Utilizes a distributed caching system like Redis.

13. **Database Shards:**
    - The databases for each microservice are sharded to distribute data across multiple database instances, enhancing database scalability.

14. **Content Delivery Network (CDN):**
    - Distributes static content globally, reducing latency by serving content from servers located closer to the end-users.

### Technology and Framework Stack

1. **Frontend**
- **Framework:** React.js or Angular
- **State Management:** Redux or Context API
- **Styling:** Tailwind or CSS
- **HTTP Requests:** Axios or Fetch API
- **Real-time Updates:** WebSocket

2. **Backend**
- **Framework:** Node.js/Express.js or Flask/Django or Spring Boot or Gin
- **API Gateway:** Express Gateway or Kong
- **Authentication:** OAuth 2.0, JWT
- **Authorization:** Role-based access control (RBAC)
- **WebSockets:** Socket.IO or native WebSocket support

3. **Database**
- **Database:** PostgreSQL or MySQL
- **NoSQL Database:** MongoDB or Cassandra
- **Caching:** Redis

4. **Microservices**
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **Service Discovery:** Consul or etcd
- **Message Broker:** Apache Kafka or RabbitMQ

5. **Load Balancing**
- **Load Balancer:** Nginx or HAProxy
- **Microservices Load Balancing:** Kubernetes Ingress or Istio

6. **Search**
- **Search Engine:** Elasticsearch
- **Indexing:** Apache Kafka for real-time indexing updates

7. **Content Delivery Network (CDN)**:
- **CDN Provider:** Akamai, Cloudflare, or Amazon CloudFront

8. **DevOps**:
- **Version Control:** Git
- **Continuous Integration/Continuous Deployment (CI/CD):** Jenkins, GitLab CI, or GitHub Actions
- **Monitoring:** Prometheus and Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana) or Splunk

## Data Model

### Schemas and Databases

1. **User:**
    - **Attributes:**
        - UserID (Primary Key, Integer)
        - Username (String)
        - Email (String)
        - Password (hashed, String)
        - Profile Image URL (String)
        - Registration Date (Datetime)
        - Last Login Date (Datetime)
    - **Relationships:**
        - User has many Posts (One-to-Many)
        - User has many Notifications (One-to-Many)

2. **Post:**
    - **Attributes:**
        - PostID (Primary Key, Integer)
        - UserID (Foreign Key referencing User.UserID, Integer)
        - Title (String)
        - Content (Text or Longtext)
        - Creation Date (Datetime)
        - Upvotes Count (Integer)
        - Downvotes Count (Integer)
    - **Relationships:**
        - Post belongs to one User (Many-to-One)
        - Post has many Feeds (One-to-Many)
        - Post has one Ranking (One-to-One)

3. **Feed:**
    - **Attributes:**
        - FeedID (Primary Key, Integer)
        - UserID (Foreign Key referencing User.UserID, Integer)
        - PostID (Foreign Key referencing Post.PostID, Integer)
        - Feed Type (Enum or String, e.g., "Home", "Subreddit")
        - Creation Date (Datetime)
    - **Relationships:**
        - Feed belongs to one User (Many-to-One)
        - Feed belongs to one Post (Many-to-One)

4. **Ranking:**
    - **Attributes:**
        - RankingID (Primary Key, Integer)
        - PostID (Foreign Key referencing Post.PostID, Integer)
        - Rank Score (Float or Decimal)
        - Calculation Date (Datetime)
    - **Relationships:**
        - Ranking belongs to one Post (One-to-One)

5. **Notification:**
    - **Attributes:**
        - NotificationID (Primary Key, Integer)
        - UserID (Foreign Key referencing User.UserID, Integer)
        - Content (Text or Longtext)
        - Is Read (Boolean)
        - Creation Date (Datetime)
    - **Relationships:**
        - Notification belongs to one User (Many-to-One)

## System Architecture

### Architecture Diagram

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TD
	id1[Client]
	id2[DNS]
	id3["Load Balancer (Client-side)"]
	id4[Web Server]
	id5[API Gateway]
	id6["Load Balancer (Microservices)"]
	id7[User Service]
	id8[Feed Service]
	id9[Ranking Service]
	id10[Post Service]
	id11[Notification Service]
	id12[Cache]
	id13[CDN]
	id14[Post Database Shard]
	id15[User Database Shard]

	id1 --> id2 & id13
	id1 --> id3
	id3 --> id4
	id4 --> id5
	id5 --> id6
	id6 --> id7
	id6 --> id8
	id6 --> id11
	id11 --> id1
	id7 --> id12
	id12 --> id15
	id8 --> id9
	id8 --> id10
	id10 --> id12
	id12 --> id14
```
