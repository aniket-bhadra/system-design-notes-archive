# System Design Notes

## Scaling with Increased Client Load

When a single server is connected to clients, and the number of clients increases, how do we scale the system effectively?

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
````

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

* **Rate Limiting**: If a queue receives 1000 messages per second, and the same number of concurrent queries are sent to the DB, it could crash. A consumer can be set up with rate limiting and concurrency control.
* **Control**: We can configure the consumer to process only a certain number of messages per second, regardless of how many messages are enqueued.

### Summary

⭕⭕⭕
Always identify critical (placing an order) & non-critical tasks (sending notifications), push the non-critical tasks onto a queue & execute them asynchronously,
perform the critical tasks in the most optimal way synchronously,
and on the consumer ---> set up rate limiting and concurrency control.
This way we can build a scalable system.

```markdown
# System Design for a Messaging App like WhatsApp

## Client-Server Connection

Initially, we have a simple setup where clients (Client-1, Client-2, Client-3) are connected to a single server.

## Scaling with Increased Client Load

As the number of clients increases, we need to scale our system to handle the additional load.

### Vertical Scaling
⭕⭕
- **Vertical Scaling**: This involves increasing the server's resources, such as RAM and memory. However, vertical scaling alone is not sufficient for a scalable system.

### Horizontal Scaling and Redis Pub/Sub Architecture
⭕⭕
- **Horizontal Scaling**: We increase the number of servers to distribute the load. However, due to the involvement of sockets, direct horizontal scaling is not feasible.
- **Redis Solution**: To address this, we use Redis and its pub/sub architecture to manage communication between different servers.

### Implementing a Queue System

Even with horizontal scaling and Redis, the system is not fully scalable due to the time it takes to scale. Therefore, we implement a queue system.

## Messaging Tasks
⭕⭕
The tasks involved in messaging are:
1. **A sends a message to the server**: This is a critical task because if the server does not receive the message, it will be lost.
2. **A's server confirms receipt of the message**: The server acknowledges receipt, which is crucial for ensuring the message is not lost.
3. **Server queues the message for delivery to B**: The server does not send the message to B immediately but queues it for later delivery.
4. **B's server pulls the message from the queue**: When B's server is ready, it retrieves the message from the queue.
5. **B receives the message**: The final step in the communication process where B gets the message.

## Example Scenario

- **Message from A to D**: A sends a message `{msg: "hey", to: "D"}` to the server, where "D" is connected to a different server.
- **Server Response**: Upon receiving the message, A's server acknowledges A with an "ok" and queues the message.
- **Message Delivery**: "D"'s server pulls the message from the queue when it is free and delivers it to "D".
- **Delivery Confirmation**: Once the message is delivered to "D", we can confirm to "A" that the message has been delivered.

This approach ensures that messages are delivered under all conditions, including during high traffic periods.

## Redis Pub/Sub and Queue System

The Redis pub/sub architecture is integral to this system, especially for horizontal scaling. It allows for efficient message distribution across multiple servers.

## Image Reference
⭕⭕
![System Architecture](image.png)


### message queue
Always identify critical (placing an order) & non-critical tasks (sending notifications), push the non-critical tasks onto a queue & execute them asynchronously,  
perform the critical tasks in the most optimal way synchronously,  
and on the consumer ---> set up rate limiting and concurrency control.  
This way we can build a scalable system.

A message queue is a system that allows computer programs to send and store messages to be processed later.  
It acts as a buffer, ensuring that messages are handled in an orderly fashion, even when systems are busy or working at different speeds.  
This helps maintain smooth operations by preventing programs from clashing or waiting for each other.  
This way it enables asynchronous communication.

producer ---> which pushes messages into the queue  
worker ---> which processes our messages  

### what is dead letter queue?
A dead letter queue is a special queue that stores messages that could not be processed by the main application. Think of it as a holding area for messages that could not be delivered because something went wrong. In computer terms, if a message fails to process multiple times or exceeds a certain age, it is moved to the dead letter queue. This helps keep the main message queue clean and efficient, and allows developers to investigate and handle the failed messages separately.

Producer — pushes messages into the queue  
Worker — processes our messages  

A message queue stores messages for later processing, enabling asynchronous communication and smooth coordination between systems operating at different speeds — if one server is busy, it can process messages later when free.  

A dead letter queue stores messages that could not be processed (e.g., after repeated failures or timeouts), keeping the main queue clean and allowing separate handling of failed messages.

Always identify critical (placing an order) & non-critical tasks (sending notifications), push the non-critical tasks onto a queue & execute them asynchronously, perform the critical tasks in the most optimal way synchronously, and on the worker side — set up rate limiting and concurrency control. This way we can build a scalable system.
