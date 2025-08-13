## kafka overview

Kafka is a distributed event streaming platform that:
- Handles publish-subscribe messaging at high throughput.
- Stores streams of records in a fault-tolerant, durable way.
- Allows real-time processing of these streams.

Think of it as a distributed commit log that multiple producers and consumers can write to/read from efficiently.

## core components
1. **Producer**
- Applications that **publish messages** to Kafka topics.
- Can send messages synchronously or asynchronously.
- Can specify a **key** to control which partition a message goes to.

2. **Topics**
- Named streams of records (like a category in a message system).
- A topic is split into partitions for scalability.

3. **Partitions**
- Ordered, immutable sequence of messages.
- Each message in a partition has an offset (unique ID).
- Allows parallel processing by multiple consumers.

```bash
Topic: Orders
Partitions:
    P0: msg1, msg2
    P1: msg3, msg4
    P2: msg5, msg6
```
4. **Brokers**
- Kafka servers that store data and serve clients.
- A Kafka cluster consists of multiple brokers.
- Each broker has a unique ID and can host multiple topic partitions.

5. **Leader & Followers**
- Each partition has one leader broker and zero or more followers.
- Leader handles all read/write requests for that partition.
- Followers replicate data from leader for fault tolerance.

6. **Consumer**
- Applications that subscribe to topics and process messages.
- Kafka ensures that each consumer in a consumer group gets a unique subset of partitions.

7. **Consumer Groups**
- Allow multiple consumers to share load for a topic.
- Each partition is consumed by exactly one consumer in a group.
- If a consumer fails, its partitions are reassigned.