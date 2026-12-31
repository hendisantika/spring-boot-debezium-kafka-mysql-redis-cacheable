# Spring Boot Debezium Kafka MySQL Redis Cacheable

[![Java CI with Maven](https://github.com/hendisantika/spring-boot-debezium-kafka-mysql-redis-cacheable/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-boot-debezium-kafka-mysql-redis-cacheable/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.1-brightgreen?logo=springboot)

Spring Boot-Debezium for Change Data Capture (CDC)-Kafka-MySQL-Redis-Cacheable ( All in one comprehensive example )

## Tech Stack

- Java 25
- Spring Boot 4.2.1 (Spring Kafka, Spring Data JPA, Spring Data Redis)
- Jackson 3 (`tools.jackson`)
- MySQL 9.4
- Apache Kafka (Confluent 7.6.1) + Kafka UI
- Redis
- Debezium Connect 2.7.3
- H2 (in-memory database for tests)

## Prerequisites

- JDK 25
- Docker & Docker Compose
- Maven 3.9+ (or use the bundled `./mvnw` wrapper)

## Medium

[Read the full article on Medium](https://medium.com/@htyesilyurt/spring-boot-debezium-for-change-data-capture-cdc-kafka-mysql-redis-cacheable-all-in-one-708ef5298cba)

## Architecture

![System Design](img/SystemDesign.png "System Design")

## Installation

```shell
# Clone the repository
git clone https://github.com/hendisantika/spring-boot-debezium-kafka-mysql-redis-cacheable.git

# Change directory
cd spring-boot-debezium-kafka-mysql-redis-cacheable

# Start MySQL, Kafka, Zookeeper, Kafka UI, Redis and Debezium
docker compose up -d

# Run the application
./mvnw spring-boot:run
```

| Service      | URL / Port              |
|--------------|-------------------------|
| Application  | http://localhost:8080   |
| Kafka UI     | http://localhost:9000   |
| Debezium     | http://localhost:8083   |
| MySQL        | localhost:3307          |
| Kafka        | localhost:29092         |
| Redis        | localhost:6379          |

## Build & Test

```shell
./mvnw clean verify
```

Tests run against an in-memory H2 database (see `src/test/resources/application.yml`) and the Kafka
listener is disabled with `app.kafka.listener.auto-startup=false`, so no Docker services are needed to build.

## CI/CD & Dependency Updates

- **GitHub Actions** (`.github/workflows/maven.yml`): builds and tests with JDK 25 (Temurin) on every push and pull
  request to `main`, then submits the Maven dependency graph on pushes.
- **Dependabot** (`.github/dependabot.yml`): weekly grouped updates for Maven dependencies, GitHub Actions and
  `compose.yaml` Docker images.

- `Debezium Connector`

```shell
curl --location 'http://localhost:8083/connectors' \
--header 'Content-Type: application/json' \
--data '{
    "name": "property-connector",
    "config": {
        "connector.class": "io.debezium.connector.mysql.MySqlConnector",
        "database.allowPublicKeyRetrieval":"true",
        "database.hostname": "host.docker.internal",
        "database.port": "3307",
        "database.user": "debezium",
        "database.password": "S3cret",
        "database.include.list": "debezium",
        "table.include.list": "debezium.debezium_property",
        "topic.prefix": "property",
        "schema.history.internal.kafka.bootstrap.servers":  "kafka:9092",
        "schema.history.internal.kafka.topic": "schema-changes.db",
        "database.server.id": 1
    }
}'
```

- `Kafka Consumer (Jackson 3)`

```java
private JacksonJsonDeserializer<PropertyListener> customizedJsonDeserializer() {
    JsonMapper jsonMapper = JsonMapper.builder()
            .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
            .build();

    JacksonJsonDeserializer<PropertyListener> deserializer = new JacksonJsonDeserializer<>(PropertyListener.class, jsonMapper);
    deserializer.setRemoveTypeHeaders(false);
    deserializer.addTrustedPackages("*");
    deserializer.setUseTypeMapperForKey(true);
    return deserializer;
}
```

- `Redis CacheManager`

```java

@Bean(value = "cacheManager")
public CacheManager redisCacheManager(RedisConnectionFactory redisConnectionFactory) {
    RedisCacheConfiguration redisCacheConfiguration = RedisCacheConfiguration.defaultCacheConfig()
            .disableCachingNullValues()
            .computePrefixWith(cacheName -> API_PREFIX.concat(SEPARATOR)
                    .concat(cacheName).concat(SEPARATOR))
            .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(RedisSerializer.json()));
    redisCacheConfiguration.usePrefix();

    return RedisCacheManager.RedisCacheManagerBuilder.fromConnectionFactory(redisConnectionFactory)
            .cacheDefaults(redisCacheConfiguration).build();
}
```

- `Cacheable`

```java

@Cacheable(value = "property", cacheManager = "cacheManager", key = "#key")
public String cacheProperty(String key, String value) {
    return value;
}

@CacheEvict(value = "property", cacheManager = "cacheManager", key = "#key")
public void cacheEvict(String key) {
}
```

### List Commands

Add New Property

```shell
curl --location 'localhost:8080/v1/properties' \
--header 'Content-Type: application/json' \
--data '{
    "key": "212",
    "value": "YUJI"
}'
```

Get All Properties

```shell
curl --location 'http://localhost:8080/v1/properties/all'
```

Get Property By Key

```shell
curl --location 'localhost:8080/v1/properties?key=212'
```

Update Property

```shell
curl --location --request PUT 'localhost:8080/v1/properties' \
--header 'Content-Type: application/json' \
--data '{
    "key": "001",
    "value": "JUJUTSU"
}'
```
