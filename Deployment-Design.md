## Problem Statement

One of the most common problems facing developers and operators is how to roll out new versions of applications uninterruptibly.  At the root, this process consists of two phases: starting a set of processes, and stopping a (disjoint) set of processes.  The details of how these phases are executed in a multi-datacenter environment may vary wildly from site to site.  For example, these phases may or may not happen concurrently.  Additional restrictions may apply, such as how long to wait before traffic is routed to a newly created process.  Another typical aspect of this task is the configuration of external systems, such as reverse proxies for load balancing.

In the Apache Mesos model, where process placement is typically done dynamically, these configuration tasks must happen in response to the resource allocator and scheduler.  The purpose of this exercise is to explore what features Marathon can provide to ease the entire deployment process, including the configuration of supporting systems.  Marathon's current feature set is opinionated regarding how to implement custom application provisioning logic -- that is, Marathon provides useful primitives that can be composed to solve a wide variety of problems.  Marathon exposes this functionality through a simple _RESTful_ HTTP interface to maximize scriptability from programming languages already in wide use for operations automation.

## Example Use Cases

### Rolling restart

  - Given that `N` instances of an application are currently running in the
    cluster, restart them
  - Ensure that there are at least `N` healthy instances available for servicing
    requests at all times
  - Allow for dynamic reconfiguration of load balancers such that no production
    traffic is routed to a down instance

### Rolling upgrade

  - Similar to a rolling restart (outlined above)
  - Operators should be able to control the transition strategy
    - An example transition strategy:
      - Bring up the full complement of new application instances
      - Optionally wait for health checks to pass on new instances before redirecting traffic
      - Reconfigure load balancers to direct traffic to the new instances
      - Optionally wait before killling old instances in case of a rollback
      - Kill all of the old application instances
    - Another strategy:
      - Bring up new instances one-at-a-time
        - As each instance comes up, add it to the load balancer
        - Remove an old instance from the load balancer before killing it
    - Yet another strategy:
      - Bring up new instances incrementally in batches, e.g. _5%, 25%, 100%_
      - Perform health checks on each batch, rolling back on failure
      - On successfully deploying all batches of the new version, transition traffic
        over to the new instances gradually via load balancer configuration

## Proposed New Features

- Immutable application definitions
    - This allows apps to be properly versioned and opens the door to rollbacks
    - Versions are derived from time stamps and exposed to users in human-friendly ISO date format
- Application groups
  - These will be immutable and versioned
  - Each member application has an `instances` member (as currently implemented).
      The ratio of a group's tasks belonging to a a given member application "&alpha;"
      is given by the following equation:
    - ratio<sub>&alpha;</sub> = app<sub>&alpha;</sub>.instances /
        &Sigma;<sub>i: 0 .. N</sub> app<sub>i</sub>.instances
  - There is a `.../scale` endpoint that updates the instances parameter of each
    member application, maintaining the relative ratios among the members
- Configurable task health checks
  - The default health check defers to Mesos' knowledge of the task state  
    `TASK_RUNNING => healthy`
  - Initially, HTTP and TCP health checks are supported.
  - Marathon in turn provides a `health` member of the task resource
    via the _REST_ API.
  - Tasks that do not become healthy within a certain time period are killed
- Configurable application group scale-up and scale-down strategies
  - Update (PUT) operations yield a redirect to a new version of the resouce
  - Support for rolling back to a previous configuration
- Richer API support for events
  - New _REST_ endpoint for per-app event streams (chunked transfer), newline-delimited
  - This is both more granular and more amenable to consumption by
    simple scripts than the currently supported web hook

## Overview of Proposed REST API Changes

These are example requests

- Deploy a new (version of an) application

  **Request:**

  ```
  POST /v2/apps

  {
    "id": "myApp-1.2.3",
    "cmd": "tar -xf myApp*.tgz && cd myApp* && ./start",
    "constraints": [["hostname", "UNIQUE", ""]],
    "cpus": 2.0,
    "instances": 2,
    "mem": 1024,
    "ports": [9000],
    "uris": ["http://artifacts.mycompany.com/myApp-1.2.3.tgz"]
  }
  ```

  **Response:**

- Define a per-app health check

  **Request: HTTP health check**

  ```
  PUT /v2/apps/myApp-1.2.3

  {
    "healthCheck": {
      "type": "http",
      "uri": "/api/health",
      "portIndex": 0,
      "initialDelaySeconds": 30,
      "timeoutSeconds": 30,
      "maxConsecutiveFailures": 0
    }
  }
  ```
  
  **Request: TCP health check**
  
  ```
  PUT /v2/apps/myApp-1.2.3

  {
    "healthCheck": {
      "type": "tcp",
      "portIndex": 0,
      "initialDelaySeconds": 30,
      "timeoutSeconds": 30,
      "maxConsecutiveFailures": 0
    }
  }
  ```

  **Response**

  ```
  HTTP/1.1 204 No Content
  Content-Type: application/json
  ```

- Create a new application group

  **Request**

  ```
  POST /v2/groups

  { "id": "myGroup" }
  ```

  **Response**

  ```
  HTTP/1.1 204 No Content
  Content-Type: application/json
  ```

- List an application group

  **Request**

  ```
  GET /v2/groups/myGroup
  ```

  **Response**

  ```
  HTTP/1.1 200 OK
  Content-Type: application/json

  {
    "id": "myGroup",
    "version": "2014-02-07T02:30Z",
    "apps": []
  }
  ```

- Update an application group

  **Request**

  ```
  PUT /v2/groups/myGroup

  {
    "apps": [
      { "id": "myDatabase", "instances": 5, ... },
      { "id": "myCache", "instances": 3, ... },
      { "id": "myService", "instances": 7, ... }
    ],

    "scaleUpStrategy": {
      "maxBatchSize": 2,
      "staged": {
        "steps": ["5%", "20%", "100%"],
        "stepSeconds": 300
      },
      "startupTimeout": 60,
      "watchPeriod": 60
    },

    "scaleDownStrategy": {
      "maxBatchSize": 3,
      "staged": {
        "steps": ["75%", "100%"],
        "stepSeconds": 180
      }
    }

  }
  ```

  **Response**

  ```
  HTTP/1.1 204 No Content
  Content-Type: application/json
  ```

- Scale an application group, maintaining relative instance ratios

  **Request**

  ```
  POST /v2/groups/myGroup/scale
  
  { "factor": 3.0 }
  ```

  **Response**

  ```
  HTTP/1.1 200 OK
  Content-Type: application/json

  {
    "apps": [
      { "id": "myDatabase", "instances": 15, ... },
      { "id": "myCache", "instances": 9, ... },
      { "id": "myService", "instances": 21, ... }
    ],

    "scaleUpStrategy": {
      "maxBatchSize": 2,
      "staged": {
        "steps": ["5%", "20%", "100%"],
        "stepSeconds": 300
      },
      "startupTimeout": 60,
      "watchPeriod": 60
    },

    "scaleDownStrategy": {
      "maxBatchSize": 3,
      "staged": {
        "steps": ["75%", "100%"],
        "stepSeconds": 180
      }
    }

  }
  ```

- Roll back to a previous configuration of an application group

  **Request**

  ```
  PUT /v2/groups/myGroup
  
  { "version": "2014-02-07T02:30Z" }
  ```

  **Response**

  ```
  HTTP/1.1 200 OK
  Content-Type: application/json

  {
    "id": "myGroup",
    "version": "2014-02-07T02:30Z",
    "apps": []
  }
  ```

- Destroy an application group

  **Request**

  ```
  DELETE /v2/groups/myGroup
  ```

  **Response**

  ```
  HTTP/1.1 204 No Content
  Content-Type: application/json
  ```

- Get a stream of events for an app

  **Request**

  ```
  GET /v2/apps/myApp-1.2.3/events
  ```

  **Response**

  ```
  HTTP/1.1 200 OK
  Content-Type: text/plain
  Transfer-Encoding: chunked

  ...
  ```
