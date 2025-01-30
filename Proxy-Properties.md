# Proxy Properties

| Property                                | Description                                                                                    | Default                                                                                                                                                                                                  | Allowed Values / Syntax                                                                                                                                         |
| --------------------------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scheme`                                | proxy protocol                                                                                 | <ul><li>`https` for numeric port ends with '443'</li><li>`http` for numeric port otherwise</li><li>`tcp` or `udp` based on container exposed port type (`tcp` for include file) for `x:y` port</li></ul> | `http`, `https`, `tcp`, `udp`                                                                                                                                   |
| `host`                                  | proxy host                                                                                     | <ul><li>Docker: docker client IP / hostname </li><li>File: `localhost`</li></ul>                                                                                                                         | IP address, hostname                                                                                                                                            |
| `port`                                  | proxy port **(http/s)**                                                                        | lowest port returned from docker (e.g. [443,80,8080] => 80)                                                                                                                                              | number in range of `1 - 65535`                                                                                                                                  |
| `port`                                  | proxy port **(tcp/udp)**                                                                       | `0:first_port`                                                                                                                                                                                           | `x:y` <br><ul><li>**x**: port for GoDoxy to listen on.<br>**x** can be 0, which means listen on a random port</li><li>**y**: port of target container</li></ul> |
| `no_tls_verify`                         | whether skip tls verify **(https only)**                                                       | `false`                                                                                                                                                                                                  | boolean                                                                                                                                                         |
| `response_header_timeout`               | response header timeout **(http/s only)**                                                      | `60s`                                                                                                                                                                                                    | duration                                                                                                                                                        |
| `path_patterns`                         | proxy path patterns **(http/s only)**<br> only requests that matched a pattern will be proxied | `/` **(proxy all requests)**                                                                                                                                                                             | list[<sup>1</sup>](Docker-compose#list-example) of ([path patterns](https://pkg.go.dev/net/http#hdr-Patterns-ServeMux))                                         |
| `load_balance.<property>`               | enable and set field for specific load balancer, [see this](Load-balancing-configuration)      | N/A                                                                                                                                                                                                      | N/A                                                                                                                                                             |
| `middlewares.<middleware>[.<property>]` | enable and set field for specific middleware, [see this](Middlewares)                          | N/A                                                                                                                                                                                                      | N/A                                                                                                                                                             |
| `homepage.<property>`                   | [homepage specific properties](Homepage-configurations)                                        | N/A                                                                                                                                                                                                      | N/A                                                                                                                                                             |
| `healthcheck.<property>`                | [health monitoring specific properties](Health-monitoring)                                     | N/A                                                                                                                                                                                                      | N/A                                                                                                                                                             |
| `access_log.<property>`                 | [access log specific properties](Access-Log)                                                   | N/A                                                                                                                                                                                                      | N/A                                                                                                                                                             |

## Examples

### Docker compose

```yaml
services:
  app:
    ...
    labels: # using list style since github highlighting does not work well with '#' in key
      proxy.aliases: app,app-backend
      proxy.app.port: 80
      proxy.app-backend: |
        port: 8080
        healthcheck:
          path: /ping
          interval: 10s
        homepage:
          show: false
```

### Include file

```yaml
pbs:
  host: 10.0.9.98
  port: 8007
  scheme: https
  no_tls_verify: true
  homepage:
    name: Proxmox Backup Server
    icon: png/proxmox.png
```
