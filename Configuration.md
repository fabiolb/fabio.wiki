fabio is configured to listen on port 9999 for HTTP traffic and uses
consul on `localhost:8500` as the default registry backend. To configure
additional listeners, different backends, enable metrics reporting or
change other configuration parameters please check the well documented
[fabio.properties](https://raw.githubusercontent.com/eBay/fabio/master/fabio.properties)
file. Each property value can also be configured via a corresponding
environment variable which has the dots replaced with underscores.

Example:

```
# fabio.properties
metrics.target = stdout

# correspondig env var
metrics_target=stdout ./fabio
```
