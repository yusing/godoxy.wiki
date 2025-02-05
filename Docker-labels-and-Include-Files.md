# Docker Labels and Include Files

## Why Use Labels?

Using labels, you can:

- Configure proxy settings (port, scheme, etc.)
- Set aliases for your services
- Specify middlewares, homepage config, etc.

## What Are Include Files?

- Include files are YAML files that are used to configure additional routes, typically for non-Docker apps.
- They are under `config/` directory, with a meaningful name like `config/pve.yml` (means routes are from Proxmox VMs/LXCs)
- They support hot-reloading (automatic reloading when file changes)

## How to Use Labels in Docker Compose to Work With GoDoxy

### Prerequisites

1. Use the `key: value` format for labels, not `- key=value`.
2. End multiline YAML strings with `|`.

### Label Syntax

There are two types of label syntax:

1. **Full Namespace (traefik like)**

   ```yaml
   services:
     app:
       labels:
         proxy.app.middlewares.request.set_headers.X-Custom-Header1: value1,value2
   ```

2. **Inline YAML String (use `|` at the end)**

   ```yaml
   services:
     app:
       labels:
         proxy.app.middlewares.request.set_headers: |
           - X-Custom-Header1: value1
           - X-Custom-Header2: value2
   ```

3. **Mixing both (balance between convenience and readability)**
   ```yaml
   services:
     app:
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

### Example `compose.yml`

```yaml
service:
  app:
    image: app
    container_name: app
    ports:
      - 80 # e.g. frontend
      - 8080 # e.g. backend
    labels:
      proxy.app.port: 80
      proxy.app-backend.port: 8080
      # wildcard * means all services
      # put container to sleep after 1 hour of inactivity
      proxy.*.idle_timeout: 1h
      # homepage config
      proxy.app.homepage: |
        name: App
        icon: @selfhst/app.svg
        description: An app
        category: app
      # hide backend from homepage
      proxy.app-backend.homepage.show: false
```

### Example `config/app.yml`

```yaml
app:
  host: 10.0.9.98
  port: 80
  homepage:
    name: App
    icon: @selfhst/app.svg
    description: An app
    category: app
app-backend:
  host: 10.0.9.98
  port: 8080
  homepage:
    show: false
blog:
  scheme: fileserver
  root: /app/blog/public
```

Frontend now can be accessed at `http://app.domain.com/` and backend at `http://app-backend.domain.com/`.

### Example for FQDN matching

```yaml
# docker compose
services:
  app:
    ...
    labels:
      proxy.aliases: app.domain.com, app-backend.domain.com
      proxy.#1.port: 80 # #1 points to the first service `app.domain.com`
      proxy.#2.port: 8080 # #2 points to the second service `app-backend.domain.com`

# include file
app.domain.com:
  ...
app-backend.domain.com:
  ...
```

### Docker Troubleshooting

- If containers are not showing in the proxy list, make sure to map their ports:
  ```yaml
  services:
    nginx-1:
      ports:
        - 80
  ```

## Key Proxy Properties

1. **scheme**: Tells the proxy server what protocol to use to connect to your app

   - **Default**: Automatically determined based on the port.
   - **Values**: `http`, `https`, `tcp`, `udp`

2. **host**: Tells the proxy server what IP/hostname to connect to your app

   - **Docker**: The IP or hostname of the Docker client.
   - **File**: Typically `localhost`.

3. **port**: Tell the proxy server which port to connect to

   - **HTTP/HTTPS**: e.g., `80`, `443`
   - **TCP/UDP**: The port for GoDoxy to listen on, mapped to the target container's port. (e.g. `8080:80`)

4. **no_tls_verify** (optional): Whether skips TLS verification when **scheme is https**.

   - **Default**: `false`
   - **Values**: `true`, `false`

5. **path_patterns** (optional): Specifies proxy path patterns (HTTP/HTTPS).
   - **Example**:
     - `/` (proxies all requests)
     - `GET /v1` (proxies only GET requests to `/v1/*`)

## Key File Server Properties

1. **scheme**: set it to `fileserver`

2. **root**: the root directory to serve files from

### Full Documentation

#### Docker Labels

**Parts surrounded by `[]` are optional**

**Note that if `alias` of `proxy.<alias>.<property>` is not in `proxy.aliases` it will be created automatically**

| Label                       | Description                                                          | Example                            | Default                     | Accepted values                                                           |
| --------------------------- | -------------------------------------------------------------------- | ---------------------------------- | --------------------------- | ------------------------------------------------------------------------- |
| `proxy.aliases`             | comma separated subdomains / FQDN (no trailing dot) for url matching | `app`, `app.domain.com`, `app-tcp` | `container_name`            | any                                                                       |
| `proxy.exclude`             | should GoDoxy ignore this container                                  |                                    | false                       | boolean                                                                   |
| `proxy.idle_timeout`        | inactivity timeout before put it into sleep **(http/s only)**        | `1h`                               | empty or `0` **(disabled)** | `number[unit]...` <br>e.g. `1m30s`                                        |
| `proxy.wake_timeout`        | time to wait for target site to be ready                             |                                    | `30s`                       | `number[unit]...` (e.g. `1h30m10s`)                                       |
| `proxy.stop_method`         | method to stop after `idle_timeout`                                  |                                    | `stop`                      | `stop`, `pause`, `kill`                                                   |
| `proxy.stop_timeout`        | time to wait for stop command                                        |                                    | `10s`                       | `number[unit]...`                                                         |
| `proxy.stop_signal`         | signal sent to container for `stop` and `kill` methods               |                                    | docker's default            | `SIGINT`, `SIGTERM`, `SIGHUP`, `SIGQUIT` and those without **SIG** prefix |
| `proxy.start_endpoint`      | allow waking only from specific endpoint                             | `/start`                           | empty                       | relative path                                                             |
| `proxy.<alias>.<property>`  | set field for specific alias                                         | `proxy.gitlab-ssh.scheme`          | N/A                         | N/A                                                                       |
| `proxy.#<index>.<property>` | set field for alias at index (starting from **1**)                   | `proxy.#3.port`                    | N/A                         | N/A                                                                       |
| `proxy.*.<property>`        | set field for all aliases                                            | `proxy.*.set_headers`              | N/A                         | N/A                                                                       |

#### Proxy Properties

| Property                                | Description                                                                                                         | Default                                                                                                                                                                                                   | Allowed Values / Syntax                                                                                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scheme`                                | route type                                                                                                          | <ul><li>`https` for numeric port ends with '443'</li><li>`http` for numeric port otherwise</li><li>`tcp` or `udp` for `x:y` port based on container exposed port type (`tcp` for include file) </li></ul> | `http`, `https`, `fileserver`, `tcp` `udp`                                                                                                                      |
| `host`                                  | proxy host                                                                                                          | <ul><li>Docker: docker client IP / hostname </li><li>File: `localhost`</li></ul>                                                                                                                          | IP address, hostname                                                                                                                                            |
| `port`                                  | proxy port **(http/s)**                                                                                             | lowest port returned from docker (e.g. [443,80,8080] => 80)                                                                                                                                               | number in range of `1 - 65535`                                                                                                                                  |
| `port`                                  | proxy port **(tcp/udp)**                                                                                            | `0:lowest_port`                                                                                                                                                                                           | `x:y` <br><ul><li>**x**: port for GoDoxy to listen on.<br>**x** can be 0, which means listen on a random port</li><li>**y**: port of target container</li></ul> |
| `no_tls_verify`                         | whether skip TLS verify when scheme is **https**                                                                    | `false`                                                                                                                                                                                                   | boolean                                                                                                                                                         |
| `response_header_timeout`               | response header timeout **❌TCP/UDP/File Server**                                                                   | `60s`                                                                                                                                                                                                     | duration                                                                                                                                                        |
| `path_patterns`                         | only requests that matched a pattern will be proxied **❌TCP/UDP**                                                  | `/` **(proxy all requests)**                                                                                                                                                                              | list of ([path patterns](https://pkg.go.dev/net/http#hdr-Patterns-ServeMux))                                                                                    |
| `rules`                                 | experimental [rule base routing](Rule-Based-Routing) **❌TCP/UDP/File Server**                                      | N/A                                                                                                                                                                                                       | N/A                                                                                                                                                             |
| `load_balance.<property>`               | enable and set field for specific load balancer **❌TCP/UDP/File Server**, [see this](Load-balancing-configuration) | N/A                                                                                                                                                                                                       | N/A                                                                                                                                                             |
| `middlewares.<middleware>[.<property>]` | enable and set field for specific middleware, [see this](Middlewares) **❌TCP/UDP**                                 | N/A                                                                                                                                                                                                       | N/A                                                                                                                                                             |
| `homepage.<property>`                   | [homepage specific properties](Homepage-configurations) **❌TCP/UDP**                                               | N/A                                                                                                                                                                                                       | N/A                                                                                                                                                             |
| `healthcheck.<property>`                | [health monitoring properties](Health-monitoring)                                                                   | N/A                                                                                                                                                                                                       | N/A                                                                                                                                                             |
| `access_log.<property>`                 | [access log properties](Access-Log) **❌TCP/UDP**                                                                   | N/A                                                                                                                                                                                                       | N/A                                                                                                                                                             |

#### Include Files

Like in docker compose, you can use x-properties in include files

```yaml
x-proxy: &proxy # ignored
  scheme: https
  middlewares:
    hideXForwarded:
    modifyRequest:
      setHeaders:
        Host: $req_host

api.example.com:
  <<: *proxy # inherit from proxy
  host: api.example.com
```

Full Example

```yaml
example: # matching `example.y.z`
  scheme: http
  host: 10.0.0.254
  port: 80
  path_patterns: # Check https://pkg.go.dev/net/http#hdr-Patterns-ServeMux for syntax
    - GET / # accept any GET request
    - POST /auth # for /auth and /auth/* accept only POST
    - GET /home/{$} # for exactly /home
  healthcheck:
    disabled: false
    path: /
    interval: 5s
  load_balance:
    link: app
    mode: ip_hash
    options:
      header: X-Forwarded-For
  middlewares:
    cidr_whitelist:
      allow:
        - 127.0.0.1
        - 10.0.0.0/8
      status_code: 403
      message: IP not allowed
    hideXForwarded:
  homepage:
    name: Example App
    icon: png/example.png
    description: An example app
    category: example
  access_log:
    buffer_size: 100
    path: /var/log/example.log
    filters:
      status_codes:
        values:
          - 200-299
          - 101
      method:
        values:
          - GET
      host:
        values:
          - example.y.z
      headers:
        negative: true
        values:
          - foo=bar
          - baz
      cidr:
        values:
          - 192.168.10.0/24
    fields:
      headers:
        default: keep
        config:
          foo: redact
      query:
        default: drop
        config:
          foo: keep
      cookies:
        default: redact
        config:
          foo: keep
```
