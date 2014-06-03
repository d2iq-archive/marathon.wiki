## Adding new commands

* Ensure the application runs
* The command should have zero (if possible) or minimal requirements for the user. Use commonly
  available commands like `curl` rather than something needing installation
* The command should download any dependencies it needs (via the `uris` attribute) and only
  do so from public resources

The goal is to keep these commands dead simple to use. Few dependencies and ease of use are key.

## Feature-specific commands

### Constraints

##### Unique hostname
```
curl -X POST -H "Content-type: application/json" localhost:8080/v1/apps/start -d '{
  "id": "sleep-unique",
  "cmd": "sleep 60",
  "instances": 3,
  "constraints": [["hostname", "UNIQUE"]]
}'
```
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

##### Togglable application, server can be toggled to pass or fail health checks
```
curl -X POST -H "Content-Type: application/json" localhost:8080/v2/apps -d '{
  "cmd": "ruby toggleServer.rb -p $PORT0",
  "cpus": 0.1,
  "healthChecks": [{
    "acceptableResponses": [200],
    "initialDelaySeconds": 3,
    "intervalSeconds": 10,
    "path": "/",
    "portIndex": 0,
    "protocol": "HTTP",
    "timeoutSeconds": 2
  }],
  "id": "recovering-app",
  "instances": 1,
  "mem": 10,
  "ports": [0],
  "uris": ["/path/to/marathon/toggleServer.rb.zip"]
  }
}'
```

And here's the ruby server (requires ruby and sinatra installed in sudo):
```
require 'sinatra'

error 403 do
  'Access forbidden'
end
$return_ok = true
get '/' do
  if $return_ok
    'Hello world!'
  else
    403
  end
end

get '/toggle' do
  $return_ok = !$return_ok
end
```
Save it as toggleServer.rb, zip it to toggleServer.rb.zip in the root of your marathon project (or where ever you want it, just supply the complete path in "uris" of the app).

When starting mesos, make sure that both 'toggleServer.rb' and 'toggleServer.rb.zip' is available as resource under your_app > "Sandbox". You can view the task in marathon and toggle its health check endpoint by hitting [http://localhost:XXXXX/toggle](http://localhost:XXXXX/toggle), where XXXXX is the port that the toggleServer.rb (and in this case the task) is running at.