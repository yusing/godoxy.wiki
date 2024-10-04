# Docker compose

## Behaviors

All docker containers are proxied / port forwarded by default, **except any of the following is true**:

- label `proxy.exclude` is **true**
- label `proxy.aliases` is not set **(not explicit)**, but
  - it's from a provider name with exclamation mark **`!`** at the end **(explicit only)**, **OR**
  - container is detected as a database (from mountpoints and exposed ports)
- container name has suffix `-old` (temporary container when container is renamed, etc.)
- container don't have any port mapped to host

## Suggestions

In order for labels to work correctly in `compose.yml`:

1. `key: value` mapping is suggested for label, instead of `- key=value`
2. you need to add `|` in the end for multiline strings.

Example

```yaml
services:
  app:
    ...
    container_name: app
    labels:
      proxy.app.middlewares.modify_request.set_headers: |
        X-Custom-Header1: value1, value2
        X-Custom-Header2: value3
      proxy.app.middlewares.modify_request.hide_headers: |
        X-Custom-Header4
        X-Custom-Header5
        X-Custom-Header6
```

## Labels

**Parts surrounded by `[]` are optional**

See also:
- [Proxy properties](https://github.com/yusing/go-proxy/wiki/Proxy-Properties#proxy-properties)
- [Homepage Properties](https://github.com/yusing/go-proxy/wiki/Homepage-configurations#properties)
- [Middleware configurations](https://github.com/yusing/go-proxy/wiki/Middlewares)

### Syntax

| Label                    | Description                                                                                                                                                         | Example                        | Default                     | Accepted values                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | --------------------------- | ------------------------------------------------------------------------- |
| `proxy.aliases`          | comma separated aliases for subdomain and label matching                                                                                                            | `gitlab,gitlab-reg,gitlab-ssh` | `container_name`            | any                                                                       |
| `proxy.exclude`          | to be excluded from `go-proxy`                                                                                                                                      |                                | false                       | boolean                                                                   |
| `proxy.idle_timeout`     | time for idle (no traffic) before put it into sleep **(http/s only)**<br> _**NOTE: idlewatcher will only be enabled containers that has non-empty `idle_timeout`**_ | `1h`                           | empty or `0` **(disabled)** | `number[unit]...` <br>e.g. `1m30s`                                           |
| `proxy.wake_timeout`     | time to wait for target site to be ready                                                                                                                            |                                | `30s`                       | `number[unit]...` (e.g. `1h30m10s`)                                                         |
| `proxy.stop_method`      | method to stop after `idle_timeout`                                                                                                                                 |                                | `stop`                      | `stop`, `pause`, `kill`                                                   |
| `proxy.stop_timeout`     | time to wait for stop command                                                                                                                                       |                                | `10s`                       | `number[unit]...`                                                         |
| `proxy.stop_signal`      | signal sent to container for `stop` and `kill` methods                                                                                                              |                                | docker's default            | `SIGINT`, `SIGTERM`, `SIGHUP`, `SIGQUIT` and those without **SIG** prefix |
| `proxy.<alias>.<property>`  | set field for specific alias                                                                                                                                        | `proxy.gitlab-ssh.scheme`      | N/A                         | N/A                                                                       |
| `proxy.#<index>.<property>` | set field for specific alias at index (starting from **1**)                                                                                                         | `proxy.#3.port`                | N/A                         | N/A                                                                       |
| `proxy.*.<property>`        | set field for all aliases                                                                                                                                           | `proxy.*.set_headers`          | N/A                         | N/A                                                                       |

[🔼Back to top](#docker-compose)



#### Key-value mapping example

Docker Compose

```yaml
services:
  nginx:
    ...
    labels:
      proxy.nginx.middlewares.modify_request.set_headers: | # remember to add the '|'
        X-Custom-Header1: value1, value2
        X-Custom-Header2: value3, value4
```

File Provider

```yaml
service_a:
    host: service_a.internal
    middlewares:
        modify_request:
            set_headers:
                X-Custom-Header1: value1, value2
                X-Custom-Header2: value3
```

[🔼Back to top](#docker-compose)

#### List example

Docker Compose

```yaml
services:
  nginx:
    ...
    labels:
      proxy.nginx.path_patterns: | # remember to add the '|'
        GET /
        POST /auth
      proxy.nginx.middlewares.modify_request.hide_headers: | # remember to add the '|'
        X-Custom-Header1
        X-Custom-Header2
```

Include file

```yaml
service_a:
    host: service_a.internal
    path_patterns:
        GET /
        POST /auth
    middlewares:
        modify_request:
            hide_headers:
                - X-Custom-Header1
                - X-Custom-Header2
```

[🔼Back to top](#docker-compose)

## Troubleshooting

-   Container not showing up in proxies list

    Please check that either `ports` or label `proxy.<alias>.port` is declared, e.g.

    ```yaml
    services:
      nginx-1: # Option 1
        ...
        ports:
          - 80
      nginx-2: # Option 2
        ...
        container_name: nginx-2
        network_mode: host
        labels:
          proxy.nginx-2.port: 80
    ```

-   Firewall issues

    If you are using `ufw` with vpn that drop all inbound traffic except vpn, run below:

    `sudo ufw allow from 172.16.0.0/16 to 100.64.0.0/10`

    Explaination:

    Docker network is usually `172.16.0.0/16`

    Tailscale is used as an example, `100.64.0.0/10` will be the CIDR

    You can also list CIDRs of all docker bridge networks by:

    `docker network inspect $(docker network ls | awk '$3 == "bridge" { print $1}') | jq -r '.[] | .Name + " " + .IPAM.Config[0].Subnet' -`

[🔼Back to top](#docker-compose)

## Docker compose examples

More examples in [here](examples/)

```yaml
volumes:
    adg-work:
    adg-conf:
    mc-data:
    palworld:
    nginx:
services:
    adg:
        image: adguard/adguardhome
        restart: unless-stopped
        labels:
            - proxy.aliases=adg,adg-dns,adg-setup
            - proxy.#1.port=80
            - proxy.#2.scheme=udp
            - proxy.#2.port=20000:dns
            - proxy.#3.port=3000
        volumes:
            - adg-work:/opt/adguardhome/work
            - adg-conf:/opt/adguardhome/conf
        ports:
            - 80
            - 3000
            - 53/udp
    mc:
        image: itzg/minecraft-server
        tty: true
        stdin_open: true
        container_name: mc
        restart: unless-stopped
        ports:
            - 25565
        labels:
            - proxy.mc.port=20001:25565
        environment:
            - EULA=TRUE
        volumes:
            - mc-data:/data
    palworld:
        image: thijsvanloef/palworld-server-docker:latest
        restart: unless-stopped
        container_name: pal
        stop_grace_period: 30s
        ports:
            - 8211/udp
            - 27015/udp
        labels:
            - proxy.aliases=pal1,pal2
            - proxy.*.scheme=udp
            - proxy.#1.port=20002:8211
            - proxy.#2.port=20003:27015
        environment: ...
        volumes:
            - palworld:/palworld
    nginx:
        image: nginx
        container_name: nginx
        volumes:
            - nginx:/usr/share/nginx/html
        ports:
            - 80
        labels:
            proxy.idle_timeout: 1m
```

[🔼Back to top](#docker-compose)

### Services URLs for above examples

-   `adg-setup.yourdomain.com`: adguard setup (first time setup)
-   `adg.yourdomain.com`: adguard dashboard
-   `nginx.yourdomain.com`: nginx
-   `yourdomain.com:2000`: adguard dns (udp)
-   `yourdomain.com:20001`: minecraft server
-   `yourdomain.com:20002`: palworld server

[🔼Back to top](#docker-compose)
