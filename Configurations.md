# Configurations

## GoDoxy Docker Compose Example (simple)

```yaml
services:
    frontend:
        image: ghcr.io/yusing/go-proxy-frontend:latest
        container_name: go-proxy-frontend
        restart: unless-stopped
        network_mode: host
        depends_on:
            - app
    app:
        image: ghcr.io/yusing/go-proxy:latest
        container_name: go-proxy
        restart: always
        network_mode: host
        environment:
            # (Optional) change this to your timezone to get correct log timestamp
            TZ: ETC/UTC
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
            - ./config:/app/config

            # (Optional) choose one of below to enable https
            # 1. use existing certificate
            # if your cert is not named `cert.crt` change `cert_path` in `config/config.yml`
            # if your cert key is not named `priv.key` change `key_path` in `config/config.yml`

            # - /path/to/certs:/app/certs

            # 2. use autocert, certs will be stored in ./certs (or other path you specify)

            # - ./certs:/app/certs
```

[🔼Back to top](#configurations)

## GoDoxy Docker Compose Example (advanced)
```yaml
services:
  frontend:
    image: reg.6uo.me/yusing/godoxy-frontend:latest
    container_name: go-proxy-frontend
    restart: unless-stopped
    network_mode: host
    # Uncomment and change this if you have changed below for `app`
    #
    # environment:
    #     GOPROXY_API_ADDR: 127.0.0.1:8888
    labels:
      proxy.aliases: "home"
      proxy.home.port: "3000"
      proxy.home.middlewares.cidr_whitelist.status_code: "403"
      proxy.home.middlewares.cidr_whitelist.message: "IP not allowed"
      proxy.home.middlewares.cidr_whitelist.allow: |
        - 10.0.4.0/22
        - 10.0.14.0/22
    depends_on:
      - app
  app:
    image: reg.6uo.me/yusing/go-proxy:latest
    container_name: go-proxy
    restart: always
    network_mode: host
    environment:
      - "TZ=Europe/Rome"

      # Change these if you need
      #
      # GOPROXY_HTTP_ADDR: :80
      # GOPROXY_HTTPS_ADDR: :443
      # GOPROXY_API_ADDR: 127.0.0.1:8888
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /shared/go-proxy:/app/config
      - /shared/go-proxy/certs:/app/certs
      - /shared/go-proxy/error_pages:/app/error_pages
      - /shared/go-proxy/middlewares:/app/middlewares
```

[🔼Back to top](#configurations)

## Config file

```yaml
providers:
  docker:
    local: $DOCKER_HOST
```

### Config file structure

The `config.yml` contains two main sections: 
 - `autocert`: cert config (optional)
 - `providers`: orchestrators (required)
   - `include`: standalone files other than `config.yml` under `config/` (optional)
   - `docker`: docker providers (optional)
   - `notification`: notification config (optional)
 - `match_domains`: a list of domains to match (optional)

### Use existing SSL cert

```yaml
autocert:
  provider: local

  cert_path: certs/cert.crt # change it only when needed
  key_path: certs/priv.key  # change it only when needed
```

### Automatic SSL cert with cloudflare
```yaml
autocert:
  provider: cloudflare
  email: abc@gmail.com # ACME Email
  domains:             # a list of domains for cert registration
    - "*.y.z"
  options:
    auth_token: c1234565789-abcdefghijklmnopqrst # your zone API token
```

### Automatic SSL cert with other DNS providers
check [this](Supported-DNS‐01-Providers)

### Orchestrators
```yaml
providers:
  include:
    - file1.yml
    - file2.yml

  docker:
    # $DOCKER_HOST implies environment variable `DOCKER_HOST` or unix:///var/run/docker.sock (by default)
    local: $DOCKER_HOST

    # explicit only mode:
    # only containers with explicit aliases will be proxied
    # add "!" after provider name to enable explicit only mode
    local!: $DOCKER_HOST
  
    # add more docker providers if needed
    # for address format, see https://docs.docker.com/reference/cli/dockerd/
    #
    remote-1: tcp://10.0.2.1:2375
    remote-2: ssh://root:1234@10.0.2.2

  notification:
    # Gotify
    gotify:
      url: https://gotify.my.site
      token: abcdef.12345
    # more are coming...
```

### Match Domains

```yaml
match_domains:
  - my.site
  - node1.my.app
```

If no `match_domains` defined, any host of `alias.domain` will match
 - https://app1.y.z will match alias `app1` for any domain in form of `y.z`
 - https://app1.node1.y.z will only match alias `app.node1`

If any `match_domains` defined, only host of `alias.[one of match_domains]` will match, for example: `match_domains: [node1.my.app, my.site]`

- `https://app1.my.app`, `https://app1.my.net`, etc. will not match even if `app1` exists
- only `https://*.node1.my.app` and `https://*.my.site` will match

### Non-hotreloadable options

```yaml
# timeout for shutdown (in seconds)
timeout_shutdown: 5

# global setting redirect http requests to https (if https available, otherwise this will be ignored)
# proxy.<alias>.middlewares.redirect_http will override this
redirect_to_https: false
```

[🔼Back to top](#configurations)

## Include file example

Simple

`example.y.z` -> `https://localhost:8989`

```yaml
example:
  scheme: https
  port: 8989
```

Advanced

```yaml
example: # matching `example.y.z`
  scheme: https
  host: 10.0.0.1
  port: 80
  path_patterns: # Check https://pkg.go.dev/net/http#hdr-Patterns-ServeMux for syntax
    - GET / # accept any GET request
    - POST /auth # for /auth and /auth/* accept only POST
    - GET /home/{$} # for exactly /home
  no_tls_verify: false
  middlewares:
    cidr_whitelist:
      allow:
        - 127.0.0.1
        - 10.0.0.0/8
      status_code: 403
      message: "IP not allowed"
  homepage:
    name: Example App
    icon: png/example.png
    description: An example app
    category: example
  healthcheck:
    disable: false
    use_get: true
    path: /ping
    interval: 5s
    timeout: 2s
```
[🔼Back to top](#configurations)

## Multi docker nodes setup

On the other node, e.g. _server-1_ running on `10.0.0.2`, run this docker compose

```yml
docker-proxy:
  container_name: docker-proxy
  image: tecnativa/docker-socket-proxy
  privileged: true
  environment:
    - ALLOW_START=1
    - ALLOW_STOP=1
    - ALLOW_RESTARTS=1
    - CONTAINERS=1
    - EVENTS=1
    - PING=1
    - POST=1
    - VERSION=1
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
  restart: always
  ports:
    - 10.0.0.2:2375:2375

    # or less secure way
    # - 2375:2375
```

Add it into your `config.yml`

```yml
autocert:
  ...

providers:
  include:
    ...
  docker:
    ...
    server-1: tcp://10.0.0.2:2375
```

[🔼Back to top](#configurations)