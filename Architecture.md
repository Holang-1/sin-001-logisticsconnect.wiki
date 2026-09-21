
# LogisticsConnect Architecture

## Overview

LogisticsConnect is structured as a collection of independent services.

Each service has a specific responsibility and communicates with other services through REST or ActiveMQ.

## Services

```text
Hub Service
    Port: 7051

Delay Stage Service
    Port: 7052

Transit Service
    Port: 7053

ActiveMQ
    Port: 61616
```

## Communication

There are two communication patterns.

### REST

REST is used when a service needs an immediate response.

```text
Transit
   │
   │ HTTP GET
   ▼
Hub Service
```

### ActiveMQ

ActiveMQ is used for asynchronous updates.

```text
Delay Stage Service
        │
        │ publish
        ▼
    ActiveMQ
        │
        │ subscribe
        ▼
Transit Service
```

## Complete Architecture

```text
                         ┌─────────────────┐
                         │   Hub Service   │
                         │      7051       │
                         └────────┬────────┘
                                  │
                                REST
                                  │
                                  ▼
                         ┌─────────────────┐
                         │ Transit Service │
                         │      7053       │
                         └────────┬────────┘
                                  │
                         ┌────────┴────────┐
                         │                 │
                         ▼                 ▼
                ETA Calculation      ActiveMQ
                                         │
                                         │
                                         ▼
                                ┌─────────────────┐
                                │ Delay Stage     │
                                │ Service :7052   │
                                └─────────────────┘
```

## Startup Dependencies

The recommended startup order is:

```text
ActiveMQ
   ↓
Hub Service
   ↓
Delay Stage Service
   ↓
Transit Service
```

## Request Flow

A typical transit request follows:

```text
Client
  ↓
Transit Service
  ↓
Hub Service
  ↓
Hub information
  ↓
DistanceEstimator
  ↓
TimeEstimator
  ↓
Delay stages from MQ
  ↓
ETA
  ↓
Client
```

## Design Responsibilities

The services are intentionally separated.

### Hub Service

Responsible for hub information.

### Delay Stage Service

Responsible for hub delays.

### Transit Service

Responsible for transit and ETA calculations.

### ActiveMQ

Responsible for asynchronous messaging.

This separation prevents the Transit Service from directly owning all logistics data.
