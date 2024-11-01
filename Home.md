# Welcome to the GoDoxy wiki!

## Docker Image

**Stable**: `ghcr.io/yusing/go-proxy:latest`

**Nightly**: `reg.6uo.me/yusing/go-proxy:latest`

## Commands line arguments

| Argument          | Description                                                                                        | Example                             |
| ----------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------- |
| empty             | start proxy server                                                                                 |                                     |
| `validate`        | validate config and exit                                                                           |                                     |
| `reload`          | trigger a force reload of config                                                                   |                                     |
| `ls-config`       | list config and exit                                                                               | `go-proxy ls-config \| jq`          |
| `ls-routes`       | list proxy entries and exit                                                                        | `go-proxy ls-routes \| jq`          |
| `ls-icons`        | list icons from [dashboard-icons](https://github.com/walkxcode/dashboard-icons/tree/main) and exit | `go-proxy ls-icons \| grep adguard` |
| `debug-ls-mtrace` | list middleware trace **(works only in debug mode)**                                               | `go-proxy debug-ls-mtrace \| jq`    |

**Create shell alias like `alias g="docker exec go-proxy /app/go-proxy"` then run with `g <command>`**

## Environment variables

| Environment Variable           | Description                                                                | Default          | Values        |
| ------------------------------ | -------------------------------------------------------------------------- | ---------------- | ------------- |
| `GOPROXY_NO_SCHEMA_VALIDATION` | disable schema validation                                                  | `true`           | boolean       |
| `GOPROXY_DEBUG`                | enable debug behaviors                                                     | `false`          | boolean       |
| `GOPROXY_API_JWT_SECRET`       | base64 JWT secret for api server, generated with `openssl rand -base64 32` | random           | string        |
| `GOPROXY_API_JWT_TOKEN_TTL`    | JWT token TTL                                                              | `1h`             | duration      |
| `GOPROXY_API_USER`             | API/WebUI login username                                                   | `admin`          | string        |
| `GOPROXY_API_PASSWORD`         | API/WebUI login password                                                   | `password`       | string        |
| `GOPROXY_HTTP_ADDR`            | http server listening address                                              | `:80`            | `[host]:port` |
| `GOPROXY_HTTPS_ADDR`           | https server listening address (if enabled)                                | `:443`           | `[host]:port` |
| `GOPROXY_API_ADDR`             | api server listening address                                               | `127.0.0.1:8888` | `[host]:port` |

## Use JSON Schema in VSCode

Copy [`.vscode/settings.example.json`](https://github.com/yusing/go-proxy/.vscode/settings.example.json) to `.vscode/settings.json` and modify it to fit your needs

See also:

- [Docker compose example](Configurations#godoxy-docker-compose-example-simple)
- [Config file example](Configurations#config-file-example)
- [Custom Error Page](Middlewares#Custom-error-pages)
- [Proxy Properties](Proxy-Properties)
- [Homepage Properties](Homepage-configurations#properties)
- [Health monitoring](Health-monitoring)