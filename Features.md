The following list provides a list of features supported by fabio. 
More configuration options can be found in the [fabio.properties](https://github.com/eBay/fabio/blob/master/fabio.properties) file.

## HTTP Header Support
##### 1.1.3

In addition, to injecting the `Forwarded` and `X-Real-Ip` headers the `X-Forwarded-For`, `X-Forwarded-Port` and `X-Forwarded-Proto` headers are added to HTTP(S) and Websocket requests. Custom headers for the ip address and protocol can be configured with the `proxy.header.clientip`, `proxy.header.tls` and `proxy.header.tls.value` options.

## PROXY Protocol Support
##### 1.1.3

fabio transparently supports the HA Proxy [PROXY protocol](http://www.haproxy.org/download/1.5/doc/proxy-protocol.txt) version 1 which is used by HA Proxy, (Amazon ELB)[http://docs.aws.amazon.com/ElasticLoadBalancing/latest/DeveloperGuide/enable-proxy-protocol.html] 
and others to transmit the remote address and port of the client without using headers.

## Websocket Support
##### 1.0.5

fabio transparently supports Websocket connections by detecting the `Upgrade: websocket` header in the incoming HTTP(S) request.