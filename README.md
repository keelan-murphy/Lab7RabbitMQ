# Lab7RabbitMQ

## What is the difference between a producer, a queue and a consumer?

The producer is the FastAPI app. It publishes an order and does not process it. The queue, `orders_queue`, holds the message until a worker is ready. The consumer is `app/worker.py`. It receives the message, processes it, and then sends an ACK.

## When the worker was stopped, why did the Ready count increase?

Nothing was connected to take messages off the queue. Each order published from Swagger stayed in the queue, so Ready went up. I saw Ready reach 5 while Consumers was 0.

## What changed in RabbitMQ Management while the worker was processing a message?

Consumers became 1. During the 12-second wait, Unacknowledged was about 1 because the message had been delivered and the worker had not sent an ACK yet. After `Processed` was printed, Unacknowledged returned to 0 and Ready fell. When every order was finished, Ready and Unacknowledged were both 0.

## What does HTTP 202 Accepted tell the client, and what does it not guarantee?

202 means the order was accepted and placed on the queue. It does not mean a worker has processed it, and it does not mean a payment or a database update succeeded.

## Why is await useful when a FastAPI endpoint communicates with RabbitMQ?

The endpoint has to wait for the network while it connects to RabbitMQ and publishes. `await` pauses that request so the event loop can handle other requests instead of blocking the whole API.

## What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?

RabbitMQ was allowed to send a second message before the first one was acknowledged, so Unacknowledged could reach 2. The worker still processed one order at a time. The `async for` loop does not handle two orders at once.

## With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?

Consumers was 2, one for each running `worker.py`. Unacknowledged could reach 2 while both workers were inside the 12-second wait, because each worker is allowed one unacknowledged message.

## What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?

I pressed Ctrl+C after `Received order` and before `Processed`. Consumers dropped from 2 to 1. RabbitMQ had no ACK for that delivery, so it gave the same order to the worker that was still running. A message can be delivered twice because the broker tracks acknowledgements, not whether the business task already happened.

## In your own words, what does an event loop do while an async function is awaiting a network operation?

It sets that function aside while the network call is unfinished and runs other work that is ready. When RabbitMQ responds, the event loop continues the function that was waiting.

## Lab 8

### What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?

Two consumers on one queue share the work, so each message goes to only one of them. A fanout exchange copies each event into every bound queue, so Notification and Analytics each get their own copy.

### When Analytics was stopped, what happened to its Ready count and to Notification processing?

Notification still received the new event and processed it. Analytics did not, and the Ready count on lab8.analytics went up until that listener was started again.

### What is the difference between order.* and order.#? Give an example that matches one but not the other.

order.* matches exactly one word after the dot, so it matches order.created but not order.created.online. order.# matches zero or more words, so it matches order.created and order.created.online.

### Why did the event_listener.py program work for different queues without new Python code?

The queue name is passed on the command line and stored in QUEUE_NAME. The same listener declares that queue and prints the body. The exchange bindings decide which messages arrive.

### What is a poison message, and why does dead lettering require a configured route?

A poison message fails every time it is processed, for example because the body is invalid. RabbitMQ only dead-letters it when the queue has a dead-letter exchange configured and the consumer rejects it without requeue. A dead-letter queue is not created automatically.