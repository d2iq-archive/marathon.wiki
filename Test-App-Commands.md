## Rules for adding commands

The goal is to keep these commands dead simple to use. Few dependencies and ease of use are key.

* The application should actually run
* The command should have zero (if possible) or minimal requirements for the user. That means
  use commonly available commands like `curl` rather than something like HTTPie (even though
  HTTPie is awesome)
* The command should download any dependencies it needs (via the `uris` attribute) and only
  do so from public resources

## Feature-specific test apps

### Health checks

Commands for testing the [health checks](https://github.com/mesosphere/marathon/wiki/Health-Checks) feature.

##### Healthy application, passes all health checks
```
curl -X POST -H "Content-Type: application/json" localhost:8080/v2/apps -d '{
  "cmd": "python -m SimpleHTTPServer $PORT0",
  "cpus": 0.1,
  "healthChecks": [{
    "acceptableResponses": [200],
    "initialDelaySeconds": 3,
    "intervalSeconds": 10,
    "path": "/",
    "portIndex": 0,
    "protocol": "HTTP",
    "timeoutSeconds": 10
  }],
  "id": "healthy-app",
  "instances": 1,
  "mem": 10,
  "ports": [0]
  }
}'
```

##### Sick application, fails all health checks
```
curl -X POST -H "Content-Type: application/json" localhost:8080/v2/apps -d '{
  "cmd": "python -m SimpleHTTPServer $PORT0",
  "cpus": 0.1,
  "healthChecks": [{
    "acceptableResponses": [200],
    "initialDelaySeconds": 3,
    "intervalSeconds": 10,
    "path": "/dead.html",
    "portIndex": 0,
    "protocol": "HTTP",
    "timeoutSeconds": 10
  }],
  "id": "sick-app",
  "instances": 1,
  "mem": 10,
  "ports": [0]
  }
}'
```
