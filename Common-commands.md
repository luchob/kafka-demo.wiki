This page describes some common and useful Kafka tools commands.

# Create a topic

Creates a topic `temperature` with replication factor of 2 and 3 partitions.

```
kafka-topics.sh \
    --create \
    --zookeeper localhost:2181 \
    --replication-factor 2 \
    --partitions 3 \
    --topic temperature
```

# Produce to a topic

Produce to topic `temperature`.

```
kafka-console-producer.sh \
    --topic temperature \
    --broker-list localhost:9092
```

# Consume from a topic with double values

Consume from topic `temperature-fahrenheit`.

```
kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic temperature-fahrenheit \
  --value-deserializer org.apache.kafka.common.serialization.DoubleDeserializer
```

# Delete a topic

Delete the topic `temperature`.

```
kafka-topics.sh \
    --delete \
    --zookeeper localhost:2181 \
    --topic word-count-input
```

# Describe consumer group

Describes the `multiple-kafka-consumer` group (topic, partions, lags, etc)

```
kafka-consumer-groups.sh \
      --bootstrap-server localhost:9092 \
      --describe \
      --group multiple-kafka-consumer
```