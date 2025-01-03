# Properties

| Property      | Description                                                                                                                                                                                                                                                                                                    | Default                                                                                          | Allowed Values / Syntax                                                                                                                                          |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|               |
| show          | whether to show the icon or not                                                                                                                                                                                                                                                                                | `true`                                                                                           | boolean                                                                                                                                                          |
| name          | display name on dashboard                                                                                                                                                                                                                                                                                      | alias (subdomain) to "Title case" and replaced whitespace ` ` and underscore `_` with hyphen `-` | string                                                                                                                                                           |
| icon          | <ul><li>Option #1: Use icon from https://github.com/walkxcode/dashboard-icons<br>_run `godoxy ls-icons` to see list of available icons_<br>`png/<filename>.png`<br>`svg/<filename>.svg`</li><li>Option #2: Absolute URL to icon</li><li>Option #3: Use icon from proxy target with `@target/` prefix</li></ul> | `png/<name>.png`                                                                                 | <ul><li>#1<br>`png/<filename>.png`<br>`svg/<filename>.svg`</li><li>#2<br>`https://example.com/<filename>.png`</li><li>#3<br>`@target/path/to/icon.png`</li></ul> |
| url           | override app URL                                                                                                                                                                                                                                                                                               | `<scheme>://<alias>.<first of match_domains>`                                                    | Absolute URL                                                                                                                                                     |
| category      | category on dashboard                                                                                                                                                                                                                                                                                          | <ul><li>`Docker` if it's a docker container</li><li>`Others` otherwise</li><ul>                  | string                                                                                                                                                           |
| description   | a short description shown under app name                                                                                                                                                                                                                                                                       | empty                                                                                            | string                                                                                                                                                           |
| widget_config | _reserved (may support widgets in the future)_                                                                                                                                                                                                                                                                 | null                                                                                             | widget specific                                                                                                                                                  |

# Examples

## Docker compose

```yaml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    restart: always
    labels:
      proxy.aliases: gitlab,gitlab-reg,gitlab-ssh
      proxy.gitlab: |
        port: 80
        homepage:
          name: GitLab
          icon: "@target/-/pwa-icons/logo-192.png"
      proxy.gitlab-reg: |
        port: 5050
        homepage:
          show: false
      proxy.gitlab-ssh: |
        port: 22223:22
        homepage:
          show: false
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
