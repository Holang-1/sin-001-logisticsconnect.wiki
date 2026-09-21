# Transit Service

## Purpose

The Transit Service calculates the estimated arrival time between two logistics hubs.

It runs on:

```text
localhost:7053
```

## Responsibilities

The Transit Service is responsible for:

1. Obtaining hub information
2. Estimating distance
3. Calculating travel time
4. Receiving delay-stage information
5. Calculating the final ETA

## Components

### HubClient

`HubClient` communicates with the Hub Service.

```text
Transit
   │
   │ HTTP
   ▼
Hub Service
```

It retrieves the information required to work with the origin and destination hubs.

---

### DistanceEstimator

`DistanceEstimator` estimates the distance between two hubs.

The original hub data does not provide sufficient geographic information for an exact road-distance calculation.

The service therefore uses an estimated distance.

---

### TimeEstimator

`TimeEstimator` converts the estimated distance into travel time.

The configured average speed is:

```text
80 km/h
```

Formula:

```text
Time = Distance / Speed
```

Example:

```text
Distance = 160 km

Time = 160 / 80
     = 2 hours
```

---

### DelayStageClient

`DelayStageClient` provides a synchronous REST client for communicating with the Delay Stage Service.

Example:

```text
GET http://localhost:7052/delay-service/H-501
```

It reads the returned delay stage.

---

### MqSubscriber

`MqSubscriber` connects Transit to ActiveMQ.

Broker:

```text
tcp://localhost:61616
```

Topic:

```text
package-status-topic
```

It receives messages such as:

```json
{
  "hubId": "H-501",
  "stage": 3
}
```

The subscriber extracts:

```text
hubId
stage
```

and makes the delay information available to Transit.

---

### ETA

The `ETA` class combines the transit information.

The calculation is:

```text
Travel Time =
Estimated Distance / 80 km/h
```

Then:

```text
Delay =
(Origin Stage + Destination Stage) × 15 minutes
```

Finally:

```text
ETA =
Current Time
+ Travel Time
+ Delay
```

## Example Calculation

Given:

```text
Origin = H-501
Destination = H-507

Distance = 160 km

Origin Stage = 2
Destination Stage = 3
```

Travel time:

```text
160 / 80
= 2 hours
```

Delay:

```text
(2 + 3) × 15
= 75 minutes
```

Total:

```text
2 hours + 75 minutes
= 3 hours 15 minutes
```

Therefore:

```text
ETA = Current Time + 3 hours 15 minutes
```

## Complete Flow

```text
Client
   │
   │ Transit request
   ▼
Transit Service
   │
   ├───────────────┐
   │               │
   ▼               ▼
HubClient       MqSubscriber
   │               │
   ▼               ▼
Hub Service     ActiveMQ
                   ▲
                   │
                   │
             Delay Stage Service
   │
   ▼
Origin + Destination
   │
   ▼
DistanceEstimator
   │
   ▼
Estimated Distance
   │
   ▼
TimeEstimator
   │
   ▼
Travel Time
   │
   ▼
ETA
```

## Port

```text
7053
```

## Dependencies

Transit depends on:

```text
Hub Service
    localhost:7051

Delay Stage Service
    localhost:7052

ActiveMQ
    localhost:61616
```

## Running

```bash
mvn clean package
mvn exec:java
```

## Troubleshooting

### ActiveMQ connection refused

Check:

```bash
sudo ss -ltnp | grep 61616
```

If nothing is returned, start ActiveMQ:

```bash
docker start activemq
```

### JMS class mismatch

The ActiveMQ client and JMS API must use compatible namespaces.

If the ActiveMQ client uses:

```text
javax.jms
```

the service should import:

```java
import javax.jms.Connection;
import javax.jms.JMSException;
```

rather than:

```java
import jakarta.jms.Connection;
```

Using incompatible JMS APIs can result in:

```text
ClassCastException
```

## Role in the System

Transit is the service that combines information from the rest of the system and turns it into an estimated arrival time.

