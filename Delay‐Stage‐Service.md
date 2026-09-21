# Delay Stage Service

## Purpose

The Delay Stage Service represents the current delay level associated with a logistics hub.

It runs on:

```text
localhost:7052
```

## Delay Stages

Delay stages range from:

```text
0 → 8
```

The stage is represented as an integer.

Example:

```text
H-501 → 3
```

## Storage

Delay-stage information is stored in memory.

This means the data exists while the service is running and is not persisted to a database.

## REST API

### Health

```http
GET /health
```

### Delay Stage

```http
GET /delay-service/{hubId}
```

Example:

```bash
curl http://localhost:7052/delay-service/H-501
```

Example response:

```json
{
  "hubId": "H-501",
  "stage": 3
}
```

## ActiveMQ Integration

The Delay Stage Service publishes delay-stage information to ActiveMQ.

### Broker

```text
tcp://localhost:61616
```

### Topic

```text
package-status-topic
```

### Message

```json
{
  "hubId": "H-501",
  "stage": 3
}
```

## Message Flow

```text
Delay Stage Service
        │
        │ publish
        ▼
ActiveMQ Topic
        │
        │ subscribe
        ▼
Transit MqSubscriber
```

## Why Include hubId?

The topic can contain messages for multiple hubs.

For example:

```json
{
  "hubId": "H-501",
  "stage": 3
}
```

and:

```json
{
  "hubId": "H-507",
  "stage": 5
}
```

The `hubId` allows Transit to identify which hub the stage belongs to.

## Port

```text
7052
```

## Running

```bash
mvn clean package
mvn exec:java
```

## Health Check

```bash
curl http://localhost:7052/health
```

## Role in the System

The Delay Stage Service owns the delay-stage information.

It can expose that information synchronously through REST and publish updates asynchronously through ActiveMQ.
