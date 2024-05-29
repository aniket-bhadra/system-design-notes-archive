
```markdown
# System Design Notes

## Scaling with Increased Client Load

When a single server is connected to a client, and the number of clients increases, then how to scale the system effectively?

### Horizontal Scaling and Auto Scaling Group Policy (ASGP)

Horizontal scaling involves increasing the number of server instances as the number of clients increases. However, this approach has its drawbacks:

- **Auto Scaling Delay**: It takes time for auto scaling to set up new instances, which can result in high latency for users during the scaling process.
- **Cost**: Horizontal scaling can be costly.
- **Database Load**: Relying solely on horizontal scaling increases the load on the database (DB). Each server instance attempts to connect with the DB, leading to a higher number of queries and the potential to overwhelm the DB.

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

This approach is not ideal as it keeps the server busy with non-critical tasks, such as sending the email.

#### Backend Code for a Scalable System

In a scalable system, non-critical tasks are pushed to a message queue.

```plaintext
Route: /order
1. Collect the payment.
2. Queue the task to send the email notification.
3. End the response.
```

The email sending task is enqueued, which can be executed immediately or later, depending on the situation. This frees up the server to handle another critical task.

#### Consumer Setup

A consumer is set up on the queue as a separate process that reads messages from the queue and processes them, such as sending emails or additional notifications. This reduces the server's load.

In the simplest terms, a consumer is a separate process that monitors a message queue and takes care of processing the messages that come into that queue. 

### Queue System

A queue system offers more control:

- **Rate Limiting**: If a queue receives 1000 messages per second, and the same number of concurrent queries are sent to the DB, it could crash. A consumer can be set up with rate limiting and concurrency control.
- **Control**: We can configure the consumer to process only a certain number of messages per second, regardless of how many messages are enqueued.

### Summary
⭕⭕⭕
Always identify critical & non-critical tasks, push the non-critical task on queue & execute it asynchronously,  
perform the critical task in the most optimal way synchronously,  
and on consumer--->setup rate limiter, concurrency control.  
This way we can build a scalable system.

