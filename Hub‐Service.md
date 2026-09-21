# Hub Service

## Purpose

The Hub Service provides logistics hub information to other services.

It runs on:

```text
localhost:7051
```

## Responsibilities

The service is responsible for:

* Loading hub information
* Cleaning/normalising hub data
* Making hub information available through REST
* Providing hub information to other services

## Hub Model

A hub contains:

```text
Hub
├── id
├── province
├── sortingCenter
└── active
```

## Data Source

The hub information originates from the project's hub data.

The Hub Service is responsible for exposing this information through its API.

Other services should communicate with the Hub Service rather than independently loading the original data source.

## API

### Health

```http
GET /health
```

Returns:

```text
OK
```

### All Hubs

```http
GET /hub-service/hubs/
```

Returns the available hubs.

### Hub by ID

```http
GET /hub-service/hubs/{id}
```

Example:

```bash
curl http://localhost:7051/hub-service/hubs/H-501
```

### Province

```http
GET /hub-service/hubs/province/{province}
```

## Communication

The Hub Service primarily uses HTTP.

```text
Client / Transit
       │
       │ HTTP
       ▼
 Hub Service
```

## Port

```text
7051
```

## Running

```bash
mvn clean package
mvn exec:java
```

## Health Check

```bash
curl http://localhost:7051/health
```

## Role in the System

The Hub Service acts as the service responsible for hub information.

Transit uses it through `HubClient`.

This means Transit does not need to directly access the hub data source.
