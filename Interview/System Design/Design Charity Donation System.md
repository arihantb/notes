---
author: Arihant Bedagkar
title: design-charity-donation-system
created on: 03-01-2024, 09:26 PM
tags:
  - system_design
  - charity_donation
---
## Requirements

### Functional Requirements

1. $3$-day charity event for $3$ million users.
2. Logged in using an app.
3. Email on payment success/failure.
4. Past donations are visible.

### Non-functional Requirements

1. High Availability:
    - Making data redundant.
    - Asynchronous request retries (using queues).
2. Low Latency:
    - Static content related to charity information could be stored on CDN.
    - Cache layer could be added to optimize read requests such as donation goal progress.
3. Throughput:
    - Partition the traffic across multiple nodes.
4. Consistency:
    - Eventual consistency would suffice.
    - Read-after-write consistency: read from the writer node after a donation has been made.

## Back-of-the-Envelope Calculations

$3$ million requests / $3$ days
$1$ million requests/day
$10$ requests/s

We can have peak traffic which can go up to $100$ RPS at any particular time in a day.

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
        - User has many Payment Methods (One-to-Many)
        - User has many Donations (One-to-Many)

2. **Payment Method:**
    - **Attributes:**
        - PaymentMethodID (Primary Key, Integer)
        - UserID (Foreign Key referencing User.UserID, Integer)
        - Status (String)
        - Payment Type (String)
        - Last 4 Digits (Integer)
    - **Relationships:**
        - Payment Method belongs to one User (Many-to-One)
        - Payment Method has many Payment Requests (One-to-Many)

3. **Donation:**
    - **Attributes:**
        - DonationID (Primary Key, Integer)
        - UserID (Foreign Key referencing User.UserID, Integer)
        - Amount (Integer)
        - Currency (Integer)
        - Status (String)
    - **Relationships:**
        - Donation belongs to one User (Many-to-One)
        - Donation has many Payment Requests (One-to-Many)

4. **Payment Request:**
    - **Attributes:**
        - PaymentRequestID (Primary Key, Integer)
        - DonationID (Foreign Key referencing Donation.DonationID, Integer)
        - PaymentMethodID (Foreign Key referencing PaymentMethod.PaymentMethodID, Integer)
        - Status (String)
    - **Relationships:**
        - Payment Request belongs to one Donation (Many-to-One)
        - Payment Request belongs to one Payment Method (Many-to-One)

We would choose a **NoSQL** database. This is because it offers flexibility for the complex relationships, scalability for the expected user load, and efficient handling of nested data structures. The JSON-like document format in NoSQL aligns well with the system's data model.

### API Endpoints

1. **User Endpoints:**
    - Get User Profile: `GET /api/users/{userID}`
    - Create User: `POST /api/users`
    - Update User Profile: `PUT /api/users/{userID}`
    - Delete User: `DELETE /api/users/{userID}`

2. **Payment Method Endpoints:**
    - Get Payment Methods for a User: `GET /api/users/{userID}/payment-methods`
    - Add Payment Method: `POST /api/payment-methods`
    - Update Payment Method: `PUT /api/payment-methods/{paymentMethodID}`
    - Delete Payment Method: `DELETE /api/payment-methods/{paymentMethodID}`

3. **Donation Endpoints:**
    - Get User Donations: `GET /api/users/{userID}/donations`
    - Make Donation: `POST /api/donations`
    - Update Donation Status: `PUT /api/donations/{donationID}`
    - Delete Donation: `DELETE /api/donations/{donationID}`

4. **Payment Request Endpoints:**
    - Get Payment Requests for a Donation: `GET /api/donations/{donationID}/payment-requests`
    - Create Payment Request: `POST /api/payment-requests`
    - Update Payment Request Status: `PUT /api/payment-requests/{paymentRequestID}`
    - Delete Payment Request: `DELETE /api/payment-requests/{paymentRequestID}`

## System Architecture

### Architecture Diagram

```mermaid
%%{init: { "htmlLabels": true } }%%
flowchart TB
	id1[Client]
	id2[DNS]
	id3[CDN]
	id4[API Gateway]
	id5[Load Balancer]
	id6[Web Server]

subgraph Microservices
	direction TB
	id7[User Service]
	id8[Donation Service]
	id9[Payment Method Service]
	id10[Payment Attempt Service]
	id11[Notification Service]
	id12[Donation Retry Queue]
	id13[Payment Status Queue]
	id14[Donation Workers]
	id15[Notification Workers]
	id16[Rate Limiter]
end

	id17([3rd-party Payment Gateway])
	id18[Cache]

subgraph Database
	direction TB
	id19[(User Database Shard)]
	id20[(Donation Database Shard)]
	id21[(Payment Method Database Shard)]
end

	id1 --> id2 & id3
	id1 --> id4
	id4 --> id5
	id5 --> id6
	id6 --> id7 & id18
	id7 --> id8 & id19
	id8 --> id9 & id10 & id12 & id20
	id9 --> id21
	id10 --> id13 & id16
	id12 --> id14
	id13 --> id15
	id14 --> id8 & id10
	id15 --> id8 & id11
	id16 --> id17
```

To deal with transient failures from third-party, we can leverage a task queue which would retry the request after some period of time. The retry policy could utilize exponential-backoff algorithm.

Also, we can make the donation process and the notification process asynchronous. By doing this we would not have to wait for the third-party's response and this would subsequently increase our latency making the donation process much faster.
By doing it asynchronously, we can also make the traffic to third-party much smoother by introducing a rate limiter.

If there are multiple requests from same user due to a bug, then these multiple requests should not be treated as different and all except one should be discarded. We can do this by maintaining an idempotency-key.

## Failure Scenarios

### Application Layer

1. Transient Failure: Queues
2. Duplicate Requests: Idempotency
3. Eventual Consistency: Conflict Resolution/Versioning/Quorums and Consensus

### System Layer

1. Node Failure: Replication