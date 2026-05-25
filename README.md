# Apache Kafka

## Kafka Topics

- A particular stream of data within Kafka cluster
- Can have as many topics as you want
- A topic is identified by its name
- Supports any kind of message format
- Sequence of messages is called a data stream
- You cannot query topics, instead, use Kafka Producers to send data and Kafka Consumers to read the data

## Partitions and offsets

- Topics are split in partitions
- Messages sent to Kafka Topic are going to end up in these partitions
- Messages within each partition are ordered
- Each message within a partition gets an id starting from 0
- id - Kafka partition offset
- Kafka topics are immutable: once data is written to a partition, it cannot be changed

### Important notes

- Once the data is written to a partition, it cannot be changed (immutability)
- Data is kept only for a limited time (default is one week - configurable)
- Offset only have a meaning for a specific partition
- Offsets are not re-used even if previous messages have been deleted
- Order is guaranteed only within a partition (not across partitions)
- Data is assigned randomly to a partition unless a key is provided
- You can have as many partitions per topic as you want

## Producers

- Write data to topics (which are made of partitions)
- Producers know to which partition to write to (and which Kafka broker has it)
- In case of Kafka broker failures, producers will automatically recover (load is balanced to many brokers)

### Message keys

- Producers can choose to send a key with the message (string number, binary, etc.) - optional
- If key=null, data is sent round robin
- If key!=null, then all messages for that key will always go to the same partition (hashing)
- A key are typically sent if you need message ordering for a specific field

## Kafka messages anatomy

![Kafka messages anatomy](media/kafka_messages_anatomy.jpeg)

## Kafka Message Serializer

- Kafka only accepts bytes as an input from producers and sends bytes out as an output to consumers
- Message Serialization means transforming objects / data into bytes
- They are used on the value and the key
- Kafka producers come with common serializers - String (incl. JSON), Int, Float, Avro, Protobuf, etc.

## Consumers

- Consumers read data from a topic (identified by name) - pull model
- Consumers automatically know which broker to read from
- In case of broker failures, consumers know how to recover
- Data is read in order from low to high offset within each partitions

### Consumer Deserializer
- The serialization / deserialization type must not change during a topic lifecycle (create a new topic instead)

## Consumer Groups

- All the consumers in an application read data as a consumer group
- Each consumer within a group reads from exclusive partitions
- If you have more consumers than partitions, some consumers will be inactive
- It is acceptable to have multiple consumer groups on the same topic
- To create distinct consumer groups, use the consumer property `group.id`

## Consumer Offsets

- Kafka stores the offsets at which a consumer group has been reading
- The offsets committed are in Kafka topic named `__consumer_offsets`
- When a consumer in a group has processed data received from Kafka, it should be periodically committing the offsets (the Kafka broker will write to __consumer_offsets, not the group itself)
- If a consumer dies, it will be able to read back from where it left off thanks to the committed consumer offsets!

### Delivery semantics for consumers

- By default, Java Consumers will automatically commit offsets (at least once)
- There are 3 delivery semantics if you choose to commit manually
  - At least once (usually preferred)
    - Offsets are committed after the message is processed
    - If the processing goes wrong, the message will be read again
    - This can result in duplicate processing of messages. Make sure you processing is idempotent (i.e. processing again the message won't impact your systems)
  - At most once
    - Offsets are committed as soon as messages are received
    - If the processing goes wrong, some messages will be lost (they won't be read again)
  - Exactly once
    - For Kafka => Kafka workflows: use the Transactional API (easy with Kafka Streams API)
    - For Kafka => External System workflows: use an idempotent consumer

## Kafka Brokers

- A Kafka cluster is composed of multiple brokers (servers)
- Each broker is identified with its ID (integer)
- Each broker contains certain topic partitions
- After connecting to any broker (called a bootstrap broker), you will be connected to the entire cluster (Kafka clients have smart mechanics for that)
- A good number to get started is 3 brokers, but some big clusters have over 100 brokers

## Kafka Broker Discovery

- Every Kafka broker is also called a bootstrap server
- Each broker knows about all brokers, topics and partitions (metadata)

## Topic replication factor

- Topics should have a replication factor > 1 (usually between 2 an 3)
- This way if a broker is down, another broker can serve the data

### Concept of Leader for a Partition

- At any time only ONE broker can be a leader for a given partition
- Producers can only send data to the broker that is leader of a partition
- The other brokers will replicate the data
- Therefore, each partition has one leader and multiple ISR (in-sync replica)
- Kafka Producers can only write to the leader broker for a partition
- Kafka Consumers by default will read from the leader broker for a partition

#### Kafka Consumers Replica Fetching (Kafka v2.4+)

- Since Kafka 2.4, it is possible to configure consumers to read from the closest replica
- This may help improve latency, and also decrease network costs if using the cloud

## Producer Acknowledgements (acks)

- Producers can choose to receive acknowledgment of data writes:
  - `acks=0`: Producer won't wait for acknowledgment (possible data loss)
  - `acks=1`: Producer will wait for leader for acknowledgment (limited data loss)
  - `acks=all`: Leader + replicas acknowledgement (no data loss)

## Zookeeper

- Manages brokers (keeps a list of them)
- Helps in performing leader election for partitions
- Sends notifications to Kafka in case of changes (e.g. new topic, broker dies, broker comes up, delete topics, etc.)
- Kafka 2.x can't work without Zookeeper
- Kafka 3.x can work without Zookeeper (KIP-500) - using Kafka Raft instead
- Kafka 4.x will not have Zookeeper
- Zookeeper by design operated with an odd number of servers (1, 3, 5, 7)
- Has a leader (writes) the rest of the servers are followers (reads)
- Does not store consumer offsets with Kafka > v0.10

![Kafka raft](media/kafka_raft.jpeg)