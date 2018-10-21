This page describes some common and useful Kafka tools commands.

# Create a topic

```
kafka-topics.sh \
    --create \
    --zookeeper localhost:2181 \
    --replication-factor 2 \
    --partitions 3 \
    --topic temperature
```

# Produce to a topic

```
kafka-console-producer.sh \
    --topic temperature \
    --broker-list localhost:9092
```