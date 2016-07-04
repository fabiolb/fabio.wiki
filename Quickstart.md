This is how you use fabio in your setup:

1. Register your service in [consul](https://consul.io/).

   Make sure that each instance registers with a **unique ServiceID**.

2. Register a **health check** in consul as described [here](https://consul.io/docs/agent/checks.html).

   Make sure the health check is **passing** since fabio will only watch services
   which have a passing health check.

3. Register one `urlprefix-` tag per `host/path` prefix it serves, e.g.:

   * `urlprefix-/css`
   * `urlprefix-i.com/static`
   * `urlprefix-mysite.com/`

   Make sure the prefix contains **at least one slash** (`/`).

4. Start fabio without a config file (assuming a running consul agent on `localhost:8500`)
   Watch the log output how fabio picks up the route to your service.
   Try starting/stopping your service to see how the routing table changes instantly.

5. Send all your HTTP traffic to fabio on port `9999`

6. Done

To start a sample server to test the routing run the `demo/server` like this:

    ./server -addr 127.0.0.1:5000 -name svc-a -prefix /foo

and access the server direct and via fabio

    curl 127.0.0.1:5000/foo   # direct
    curl 127.0.0.1:9999/foo   # via fabio

If you want fabio to handle SSL as well set the `proxy.addr` along with the
public/private key files in
[fabio.properties](https://github.com/eBay/fabio/blob/master/fabio.properties)
and run `fabio -cfg fabio.properties`. You might also want to set the
`proxy.header.clientip`, `proxy.header.tls` and `proxy.header.tls.value`
options.

Check the [Debugging](./Features#request-debugging) section to see how to test fabio with `curl`.