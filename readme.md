# Spring Boot Kafka Integration

This Spring Boot application consumes JSON feed records from the APAC GPS and ETP Kafka topics (`test_gps_topic_apac` and `test_etp_topic_apac`). Spring Integration groups records by `orderId` and stores the groups in MongoDB. For the two-record batch below, the application releases the group when it reaches the expected record count (`count`) and appends pipe-delimited records to a local file named after the order ID. The file writer also records batch metrics in MongoDB. Use `GET /status` to see each batch's filename, expected and received counts, and status.

## Prerequisites

- JDK 11 and Bash. The checked-in Maven wrapper downloads Maven 3.8.3 on first use and needs access to Maven Central for dependencies. Run it with `bash mvnw` because the script is checked in without execute permission.
- Docker with Compose for the repository's Kafka setup, or a reachable Kafka broker and Kafka command-line tools.
- A running MongoDB instance and a writable local output directory.
- `curl` to query the status endpoint.

Run the following commands from the repository root.

## Start Kafka and MongoDB

Start the two broker services in [docker-compose.yml](docker-compose.yml). The Compose topic initialization service references a script absent from the checkout, so create the topics explicitly.

```bash
docker compose up -d zookeeper kafka
docker compose exec -T kafka kafka-topics --bootstrap-server kafka:9092 --list
```

Repeat the list command until it exits successfully. Then create the topics.

```bash
for topic in test_gps_topic_apac test_etp_topic_apac event_log; do
  docker compose exec -T kafka kafka-topics --bootstrap-server kafka:9092 \
    --create --if-not-exists --topic "$topic" --partitions 1 --replication-factor 1
done
```

Start MongoDB separately. For example, for a disposable local instance, run this in a separate terminal.

```bash
docker run --rm -p 127.0.0.1:27017:27017 mongo:7.0
```

Wait for MongoDB to report that it is waiting for connections. If you already have Kafka or MongoDB running, use those services and create the same Kafka topics on your broker. For an existing Kafka broker, run `kafka-topics` and `kafka-console-producer` directly with its host and port in `--bootstrap-server`. Keep the topic names and producer properties shown here.

## Configure, build, and run

The defaults are in [application.properties](src/main/resources/application.properties).

| Setting | Local value or default |
| --- | --- |
| `REGION` | Set to `apac` to select the configured APAC topics. |
| `kafka.broker` | `localhost:29092` from the host. The Kafka tools inside the Compose container use `kafka:9092`. |
| `spring.data.mongodb.uri` | `mongodb://localhost:27017` |
| `spring.data.mongodb.database` | `file_transfer_metrics` |
| `feed.temp.dir` | Override the checked-in Windows path with a writable directory. |

For a different broker, set `KAFKA_BROKER` to its host and port. For a different MongoDB instance, set `SPRING_DATA_MONGODB_URI` and, if needed, `SPRING_DATA_MONGODB_DATABASE`. An authenticated URI takes the form `mongodb://<username>:<password>@<host>:27017/?authSource=<auth-db>`, with placeholders replaced in your local environment.

```bash
export REGION=apac
export FEED_TEMP_DIR="$(mktemp -d)"
printf 'Feed output directory: %s\n' "$FEED_TEMP_DIR"
bash mvnw clean package
java -jar target/spring-boot-kafka-integration-jp-0.0.1-SNAPSHOT.jar
```

The Maven build includes the application's Spring context test. Wait for the application to report that it has started on port 8080 and for the feed consumer to log a partition assignment for `test_gps_topic_apac`.

## Send a GPS feed batch

In another terminal at the repository root, publish both JSON records together so they arrive within the aggregator's 10-second group timeout. The records share a generated `orderId` and an expected `count` of 2. Each line starts with the Kafka record key and a colon. The consumer uses that Kafka key in the output file.

```bash
order_id="demo-$(date +%s)-$$"
printf 'gps-1:{"orderId":"%s","value":"first","count":2}\ngps-2:{"orderId":"%s","value":"second","count":2}\n' \
  "$order_id" "$order_id" |
  docker compose exec -T kafka kafka-console-producer \
    --bootstrap-server kafka:9092 --topic test_gps_topic_apac \
    --property parse.key=true --property key.separator=:
printf 'Order ID: %s\n' "$order_id"
```

Allow a few seconds for processing, then query the status endpoint.

```bash
curl -fsS http://localhost:8080/status
```

The endpoint returns all persisted entries as a JSON array. Find the entry whose `filename` matches the printed order ID. Expect `COMPLETED` and a value of `2` in both count fields. For example, a database containing only the batch with order ID `demo-123` returns the following response.

```json
[
  {
    "filename": "demo-123",
    "messageCount": "2",
    "messageCountReceived": "2",
    "status": "COMPLETED"
  }
]
```

In the terminal where you sent the batch, set `output_dir` to the directory printed before the build and inspect the file.

```bash
output_dir="/path/to/printed/output/directory"
cat "$output_dir/$order_id"
```

The file should contain these two records in either order, with your order ID in the first column.

```text
demo-123|gps-1|first
demo-123|gps-2|second
```

Check both the API response and the file. The application saves the batch metric before attempting the file write.

When finished, stop the application and the MongoDB container you started with Ctrl+C in their respective terminals. Stop the Compose services with `docker compose stop kafka zookeeper`.
