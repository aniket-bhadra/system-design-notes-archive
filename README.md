# System Design Notes

## Table of Contents

1. [Scaling with Increased Client Load](#scaling-with-increased-client-load)
   - [Horizontal Scaling and Auto Scaling Group](#horizontal-scaling-and-auto-scaling-group)
   - [Solution: Asynchronous Operations](#solution-asynchronous-operations)
   - [Queue System](#queue-system)
   - [Summary](#summary)
2. [System Design for a Messaging App like WhatsApp](#system-design-for-a-messaging-app-like-whatsapp)
   - [Client-Server Connection](#client-server-connection)
   - [Vertical Scaling](#vertical-scaling)
   - [Horizontal Scaling and Redis Pub/Sub](#horizontal-scaling-and-redis-pubsub)
   - [Implementing a Queue System](#implementing-a-queue-system)
   - [Messaging Tasks](#messaging-tasks)
   - [Example Scenario](#example-scenario)
   - [Redis Pub/Sub and Queue System](#redis-pubsub-and-queue-system)
   - [Image Reference](#image-reference)
3. [Message Queue Basics](#message-queue-basics)
   - [What is a message queue?](#what-is-a-message-queue)
   - [What is a dead letter queue?](#what-is-a-dead-letter-queue)
4. [Delivery Guarantees](#delivery-guarantees)

---

## Scaling with Increased Client Load

When a single server is connected to clients, and the number of clients increases, how do we scale the system effectively?

### Horizontal Scaling and Auto Scaling Group

Horizontal scaling involves increasing the number of server instances as the number of clients increases (e.g. an Auto Scaling Group (ASG) with scaling policies on AWS). However, this approach has its drawbacks:

- **Auto Scaling Delay**: It takes time for auto scaling to set up new instances (launch, boot, health checks), which can result in high latency for users during the scaling process.
- **Cost**: Horizontal scaling can be costly.
- **Database Load**: Relying solely on horizontal scaling increases the load on the database (DB). Each server instance opens its own connections to the DB, leading to a higher number of queries and the potential to overwhelm the DB. Adding app servers doesn't scale the DB. Things like connection pooling, caching and read replicas help here.

### Solution: Asynchronous Operations

The solution involves doing things asynchronously, identifying critical and non-critical tasks, and handling them separately.

#### Example: E-commerce Site

- **Critical Task**: Placing an order is a critical task.
- **Non-Critical Task**: Sending a notification after placing an order is a non-critical task.

#### Backend Code for a Non-Scalable System

```plaintext
Route: /order
1. Collect the payment.
2. Send the email notification.
3. End the response.
```

This approach is not ideal because the user has to wait for the email to be sent before getting a response, and the request ties up the server longer. If the email service is slow or fails, the whole request is affected.

#### Backend Code for a Scalable System

In a scalable system, non-critical tasks are pushed to a message queue.

```plaintext
Route: /order
1. Collect the payment.
2. Queue the task to send the email notification.
3. End the response.
```

The email sending task is enqueued, which can be executed immediately or later, depending on the situation. This frees up the server to handle another critical task, and the response is faster.

#### Consumer Setup

A consumer is set up on the queue as a separate process that reads messages from the queue and processes them, such as sending emails or additional notifications. This reduces the server's load.

In the simplest terms, a consumer is a separate process that monitors a message queue and takes care of processing the messages that come into that queue.

Queues usually deliver messages **at least once** (a message can be delivered twice, e.g. after a retry). So consumers should be **idempotent**: processing the same message twice shouldn't cause a problem (like sending two emails or charging twice). A common way is to check a unique message/order id before doing the work.

### Queue System

A queue system offers more control:

- **Rate Limiting**: If a queue receives 1000 messages per second, and the same number of concurrent queries are sent to the DB, it could crash. A consumer can be set up with rate limiting and concurrency control.
- **Control**: We can configure the consumer to process only a certain number of messages per second, regardless of how many messages are enqueued. The queue acts like a buffer that absorbs traffic spikes (load leveling).
- **Retries**: If processing fails, the message can be retried instead of being lost.

### Summary

⭕⭕⭕
Always identify critical (placing an order) & non-critical tasks (sending notifications), push the non-critical tasks onto a queue & execute them asynchronously,
perform the critical tasks in the most optimal way synchronously,
and on the consumer ---> set up rate limiting and concurrency control.
This way we can build a scalable system.

---

## System Design for a Messaging App like WhatsApp

### Client-Server Connection

Initially, we have a simple setup where clients (Client-1, Client-2, Client-3) are connected to a single server.

As the number of clients increases, we need to scale our system to handle the additional load.

### Vertical Scaling

⭕⭕

- **Vertical Scaling**: This involves increasing the server's resources, such as CPU, RAM and disk. However, vertical scaling alone is not sufficient for a scalable system: there's a hardware limit, it gets expensive, and it's still a single point of failure.

### Horizontal Scaling and Redis Pub/Sub

⭕⭕

- **Horizontal Scaling**: We increase the number of servers to distribute the load. However, chat apps use long-lived connections like WebSockets, which are stateful: each client is connected to one specific server. So if A is connected to Server-1 and D is connected to Server-2, Server-1 can't push the message to D directly.
- **Redis Solution**: To address this, we use Redis and its pub/sub architecture to manage communication between different servers. Each server subscribes to channels, and when a message needs to reach a user on another server, it's published and the server holding that user's socket picks it up and delivers it.

Important: Redis pub/sub is fire-and-forget. Messages are not stored, so if a subscriber is down or offline at that moment, the message is lost. That's why we also need a queue/persistent storage for reliable delivery.

### Implementing a Queue System

Even with horizontal scaling and Redis, the system is not fully scalable and reliable: new servers take time to come up, and pub/sub doesn't guarantee delivery. So we add a queue system, which absorbs traffic spikes while scaling catches up, stores messages until they're processed, and allows retries.

### Messaging Tasks

⭕⭕
The tasks involved in messaging are:

1. **A sends a message to the server**: This is a critical task because if the server does not receive the message, it will be lost.
2. **A's server confirms receipt of the message**: The server acknowledges receipt (the single tick in WhatsApp), which is crucial for ensuring the message is not lost.
3. **Server queues the message for delivery to B**: The server does not send the message to B immediately but queues it for later delivery.
4. **B's server pulls the message from the queue**: When B's server is ready, it retrieves the message from the queue. If B is offline, the message stays stored until B reconnects (and a push notification can be sent).
5. **B receives the message**: The final step where B's device gets the message and sends back an ack (the double tick = delivered, blue ticks = read).

### Example Scenario

- **Message from A to D**: A sends a message `{msg: "hey", to: "D"}` to the server, where "D" is connected to a different server.
- **Server Response**: Upon receiving the message, A's server acknowledges A with an "ok" and queues the message.
- **Message Delivery**: "D"'s server pulls the message from the queue when it is free and delivers it to "D".
- **Delivery Confirmation**: Once "D"'s device acks the message, we can confirm to "A" that the message has been delivered.

This approach makes sure messages aren't lost even during high traffic periods: with acks, retries and stored messages, they get delivered eventually (at least once). Since a message can be redelivered, each message gets a unique id so duplicates can be ignored.

### Redis Pub/Sub and Queue System

The Redis pub/sub architecture is integral to this system, especially for horizontal scaling. It allows for efficient message distribution across multiple servers. The queue system (plus DB storage) is what gives durability and retries.

### Image Reference

⭕⭕
![System Architecture](image.png)

---

## Message Queue Basics

### What is a message queue?

A message queue is a system that allows computer programs to send and store messages to be processed later.
It acts as a buffer, ensuring that messages are handled in an orderly fashion, even when systems are busy or working at different speeds (note: strict ordering isn't guaranteed by every queue, e.g. SQS Standard vs SQS FIFO).
This helps maintain smooth operations by decoupling programs, so they don't have to wait for each other.
This way it enables asynchronous communication. If one server is busy, the message waits in the queue and gets processed when a worker is free.

- **Producer** ---> pushes messages into the queue
- **Consumer / Worker** ---> reads and processes the messages (the two names mean the same thing here)

### What is a dead letter queue?

A dead letter queue (DLQ) is a special queue that stores messages that could not be processed by the main application. Think of it as a holding area for messages that couldn't be handled because something went wrong. In computer terms, if a message fails to process multiple times (max retries) or expires, it is moved to the dead letter queue. This helps keep the main message queue clean and efficient, and allows developers to investigate and handle the failed messages separately (and re-process them after fixing the bug).

Don't just let a DLQ fill up silently, set up monitoring/alerts on it.

---

## Delivery Guarantees

How many times can a message get delivered? Three levels:

- **At-most-once**: sent once, no retries. Can be lost, but never duplicated. Example: Redis pub/sub
- **At-least-once**: retried until the consumer acks. Never lost, but can be duplicated. Most queues work like this (SQS Standard, RabbitMQ with acks), so consumers should be idempotent
- **Exactly-once**: very hard in distributed systems. In practice we do at-least-once + idempotent consumers (unique message id) to get the same effect

For messaging apps and orders: at-least-once + dedupe by message id is the usual choice.
