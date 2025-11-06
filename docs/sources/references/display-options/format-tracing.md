---
slug: '/tracing'
title: 'Tracing format'
menuTitle: Tracing format
description: Tracing format
aliases:
  - infinity
keywords:
  - data source
  - infinity
  - json
  - graphql
  - csv
  - tsv
  - xml
  - html
  - api
  - rest
labels:
  products:
    - oss
weight: 7102
---

# Visualizing data in Tracing format

You can visualize your data in the tracing format by configuring the following:

- Select **Trace** as **Format**
- Ensure you have following fields

  - `spanID` - string
  - `parentSpanID` - string
  - `traceID` - string
  - `startTime` - timestamp
  - `duration` - number
  - `serviceName` - string
  - `operationName` - string
  - `tags` - (optional) array of key-value objects or object

  For example, with the following CSV data:

```csv
spanID,parentSpanID,traceID,startTime,duration,serviceName,operationName
s1,,t1,1,10000,router,foo
s2,s1,t1,2,6000,frontend,foo
s3,s1,t1,4,4000,backend,foo
s4,s2,t1,3,1000,parsing,foo
s5,s2,t1,3,1500,formatting,foo
s6,s3,t2,5,2200,db,foo
```

The following UQL query produces a trace view:

```sql
parse-csv
| extend "startTime"=unixtime_seconds_todatetime("startTime")
```

## Using Tags

The `tags` field is optional and can be used to provide additional metadata for trace spans. Tags can be provided in two formats:

### Array Format (Common in OpenTelemetry/Jaeger)

```json
{
  "spanID": "abc123",
  "traceID": "xyz789",
  "parentSpanID": "",
  "startTime": 1609459200000,
  "duration": 1000,
  "serviceName": "api-service",
  "operationName": "GET /users",
  "tags": [
    {"key": "http.method", "value": "GET"},
    {"key": "http.status_code", "value": "200"},
    {"key": "http.url", "value": "/users"}
  ]
}
```

When using the array format, the plugin automatically converts it to an object format for better visualization in Grafana.

### Object Format

```json
{
  "spanID": "abc123",
  "traceID": "xyz789",
  "parentSpanID": "",
  "startTime": 1609459200000,
  "duration": 1000,
  "serviceName": "api-service",
  "operationName": "GET /users",
  "tags": {
    "http.method": "GET",
    "http.status_code": "200",
    "http.url": "/users"
  }
}
```
