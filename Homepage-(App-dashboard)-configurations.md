# Properties

| Property      | Description                                                                                                                                                                                                                                                                                                      | Default                                                                                       | Allowed Values / Syntax                                                                                                                                          |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|               |
| show          | whether to show the icon or not                                                                                                                                                                                                                                                                                  | `true`                                                                                        | boolean                                                                                                                                                          |
| name          | display name on dashboard                                                                                                                                                                                                                                                                                        | alias (subdomain) to lowercase and replaced whitespace ` ` and underscore `_` with hyphen `-` | string                                                                                                                                                           |
| icon          | <ul><li>Option #1: Use icon from https://github.com/walkxcode/dashboard-icons<br>_run `go-proxy ls-icons` to see list of available icons_<br>`png/<filename>.png`<br>`svg/<filename>.svg`</li><li>Option #2: Absolute URL to icon</li><li>Option #3: Use icon from proxy target with `@target/` prefix</li></ul> | empty                                                                                         | <ul><li>#1<br>`png/<filename>.png`<br>`svg/<filename>.svg`</li><li>#2<br>`https://example.com/<filename>.png`</li><li>#3<br>`@target/path/to/icon.png`</li></ul> |
| url           | override app URL                                                                                                                                                                                                                                                                                                 | proxy target url                                                                              | Absolute URL                                                                                                                                                     |
| category      | category on dashboard                                                                                                                                                                                                                                                                                            | <ul><li>`Docker` if it's a docker container</li><li>`Others` otherwise</li><ul>               | string                                                                                                                                                           |
| description   | a short description shown under app name                                                                                                                                                                                                                                                                         | empty                                                                                         | string                                                                                                                                                           |
| widget_config | _reversed_ (may support widgets in the future)                                                                                                                                                                                                                                                                   | null                                                                                          | widget specific                                                                                                                                                  |

# Example

## Docker compose
```yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    restart: always
    environment:
      ...
    ports:
      - 80
      - 22/tcp
      - 5050
    labels:
      - proxy.aliases=gitlab,gitlab-reg,gitlab-ssh
      - proxy.#1.homepage.icon=@target/-/pwa-icons/logo-192.png
      - proxy.#1.port=80
      - proxy.#2.port=5050
      - proxy.#3.port=22223:22
      - proxy.#2.homepage.show=false
      - proxy.#3.homepage.show=false
    volumes:
      ...
    shm_size: 256m
```

## Include file

```yaml
adgh:
  host: 10.0.2.1
  homepage:
    name: AdGuard Home
    icon: png/adguard-home.png
```
