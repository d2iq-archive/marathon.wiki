Health checks may be specified per application to be run against that application's tasks.

- The default health check defers to Mesos' knowledge of the task state  
  `TASK_RUNNING => healthy`
- HTTP and TCP health checks are supported.
- Marathon in turn provides a `health` member of the task resource
  via the [REST API](https://github.com/mesosphere/marathon/blob/master/REST.md).
- Health checks begin immediately after the process is up, but failures are ignored
  within `gracePeriodSeconds`, until a task becomes healthy for the first time.
- Tasks that do not become healthy after `maxConsecutiveFailures` are killed.
- A health check definition looks like this:

  ```json
  {
    "path": "/api/health",
    "portIndex": 0,
    "protocol": "HTTP",
    "gracePeriodSeconds": 30,
    "intervalSeconds": 30,
    "timeoutSeconds": 30,
    "maxConsecutiveFailures": 0
  }
  ```

    OR

  ```json
  {
    "portIndex": 0,
    "protocol": "TCP",
    "gracePeriodSeconds": 30,
    "intervalSeconds": 30,
    "timeoutSeconds": 30,
    "maxConsecutiveFailures": 0
  }
  ```

- The application health lifecycle is represented by the finite state machine in figure 1 below.  In the diagram:

    - `i` is the number of requested instances
    - `r` is the number of running instances
    - `h` is the number of healthy instances

    ![lifecycle](https://raw.githubusercontent.com/mesosphere/marathon/master/docs/img/app-state.png "Application health lifecycle")  
    Figure 1: The Application Health Lifecycle