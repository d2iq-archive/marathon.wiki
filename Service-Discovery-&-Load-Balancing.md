Once our app is up and running, we need a way to send outside traffic to it. If we're running multiple apps, they also need a way to find each other. A simple way to do this is to run a TCP proxy on each host in the cluster, and transparently forward a static port on localhost to the hosts that are running the app. That way, clients simply connect to that port, and the implementation details of discovery are completely abstracted away.

You can assign globally unique ports to each app on startup, and Marathon keeps track of the hosts and ports of app instances across the cluster. This information can be queried at `<marathon host>:<port>/v2/tasks`, and Marathon ships with a simple shell script called haproxy_cfg that turns it into a config file for HAProxy, a lightweight TCP/HTTP proxy.
To generate an HAProxy configuration from Marathon running at `localhost:8080`, use the haproxy_cfg script:

    ./bin/haproxy_cfg localhost:8080 > haproxy.cfg

To reload the HAProxy configuration without interrupting existing connections:

    haproxy -f haproxy.cfg -p haproxy.pid -sf $(cat haproxy.pid)

The configuration script and reload could be triggered frequently by Cron, to keep track of topology changes. If a node goes away between reloads, HAProxy's health check will catch it and stop sending traffic to that node. The script is just a basic example. For a full list of HAProxy configuration options, [check the docs](http://cbonte.github.io/haproxy-dconv/configuration-1.5.html).