# Docker compose

## Behaviors

All docker containers are proxied / port forwarded by default, **except any of the following is true**:

- label `proxy.exclude` is **true**
- label `proxy.aliases` is not set **(not explicit)**, but
  - it's from a provider in explicit mode (**`!`** at the end of provider name, means explicit only), **OR**
  - container is detected as a database (from mountpoints and exposed ports)
- container name has suffix `-old` (temporary container when container being renamed, etc.)
- **(For remote docker provider)** container don't have any port mapped to host

## Prerequisites

In order for labels to work correctly in `compose.yml`:

1. `key: value` mapping is suggested for label, instead of `- key=value`
2. you need to add `|` in the end for multiline strings.

## Label syntax

There are three types of label syntaxes:

1. full namespace
   ```yaml
   services:
     app:
       ...
       labels:
         proxy.app.middlewares.request.set_headers.X-Custom-Header1: value1,value2
   ```
2. multiline string as inline yaml
   ```yaml
   services:
     app:
       ...
       labels:
         proxy.app.middlewares.request.set_headers: |
           X-Custom-Header1: value1
           X-Custom-Header2: value2
   ```
3. mixed
   ```yaml
   services:
     app:
        ...
        labels:
          proxy.app.middlewares.request.set_headers: |
            X-Custom-Header1: value1
            X-Custom-Header2: value2
          proxy.app.middlewares.request.hide_headers: |
            - X-Custom-Header4
            - X-Custom-Header5
          proxy.app_backend: |
            port: 8080
            healthcheck:
              path: /ping
              interval: 10s
   ```

[🔼Back to top](#docker-compose)

## Fields

**Parts surrounded by `[]` are optional**

| Label                       | Description                                                                                                                                                         | Example                                   | Default                     | Accepted values                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | --------------------------- | ------------------------------------------------------------------------- |
| `proxy.aliases`             | comma separated aliases / full domain names for url matching                                                                                                        | `gitlab,gitlab-reg.domain.tld,gitlab-ssh` | `container_name`            | any                                                                       |
| `proxy.exclude`             | to be excluded from GoDoxy                                                                                                                                          |                                           | false                       | boolean                                                                   |
| `proxy.idle_timeout`        | time for idle (no traffic) before put it into sleep **(http/s only)**<br> _**NOTE: idlewatcher will only be enabled containers that has non-empty `idle_timeout`**_ | `1h`                                      | empty or `0` **(disabled)** | `number[unit]...` <br>e.g. `1m30s`                                        |
| `proxy.wake_timeout`        | time to wait for target site to be ready                                                                                                                            |                                           | `30s`                       | `number[unit]...` (e.g. `1h30m10s`)                                       |
| `proxy.stop_method`         | method to stop after `idle_timeout`                                                                                                                                 |                                           | `stop`                      | `stop`, `pause`, `kill`                                                   |
| `proxy.stop_timeout`        | time to wait for stop command                                                                                                                                       |                                           | `10s`                       | `number[unit]...`                                                         |
| `proxy.stop_signal`         | signal sent to container for `stop` and `kill` methods                                                                                                              |                                           | docker's default            | `SIGINT`, `SIGTERM`, `SIGHUP`, `SIGQUIT` and those without **SIG** prefix |
| `proxy.<alias>.<property>`  | set field for specific alias                                                                                                                                        | `proxy.gitlab-ssh.scheme`                 | N/A                         | N/A                                                                       |
| `proxy.#<index>.<property>` | set field for specific alias at index (starting from **1**)                                                                                                         | `proxy.#3.port`                           | N/A                         | N/A                                                                       |
| `proxy.*.<property>`        | set field for all aliases                                                                                                                                           | `proxy.*.set_headers`                     | N/A                         | N/A                                                                       |

**Note that if `alias` of `proxy.<alias>.<property>` is not in `proxy.aliases` it will be creted automatically**

See also:

- [Proxy properties](Proxy-Properties#proxy-properties)
- [Homepage Properties](Homepage-configurations#properties)
- [Middleware configurations](Middlewares)

[🔼Back to top](#docker-compose)

## Troubleshooting

- Container not showing up in proxies list

  **(For external docker providers)** make sure `ports` is declared so that they're mapped to host, e.g.

  ```yaml
  services:
    nginx-1:
      ...
      ports:
        - 80
  ```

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
      proxy.aliases: adg,adg-dns,adg-setup
      proxy.adg.port: 80
      proxy.adg-dns: |
        scheme: udp
        port: 20000:53
      proxy.adg-setup.port: 3000
    volumes:
      - adg-work:/opt/adguardhome/work
      - adg-conf:/opt/adguardhome/conf
  mc:
    image: itzg/minecraft-server
    tty: true
    stdin_open: true
    container_name: mc
    restart: unless-stopped
    labels:
      proxy.mc.port: 20001:25565
    environment:
      - EULA=TRUE
    volumes:
      - mc-data:/data
  palworld:
    image: thijsvanloef/palworld-server-docker:latest
    restart: unless-stopped
    container_name: pal
    stop_grace_period: 30s
    expose:
      - 8211/udp
      - 27015/udp
    labels:
      proxy.pal.port: 20002:8211
      proxy.pal2.port: 20003:27015
      proxy.*.scheme: udp
    environment: ...
    volumes:
      - palworld:/palworld
  nginx:
    image: nginx
    container_name: nginx
    volumes:
      - nginx:/usr/share/nginx/html
    labels:
      proxy.idle_timeout: 1m
```

[🔼Back to top](#docker-compose)

### Services URLs for above examples

- `adg-setup.yourdomain.com`: adguard setup (first time setup)
- `adg.yourdomain.com`: adguard dashboard
- `nginx.yourdomain.com`: nginx
- `yourdomain.com:20000`: adguard dns (udp)
- `yourdomain.com:20001`: minecraft server
- `yourdomain.com:20002`: palworld server

[🔼Back to top](#docker-compose)
