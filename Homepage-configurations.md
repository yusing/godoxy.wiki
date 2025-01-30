# Homepage Configurations

**Starting from v0.9, you can edit, hide/unhide apps directly from WebUI.**

## Properties

| Property      | Description                                                                                                                                                                                 | Default                                                                                          | Allowed Values / Syntax                                                                                                                                         |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|               |
| show          | whether to show the icon or not                                                                                                                                                             | `true`                                                                                           | boolean                                                                                                                                                         |
| name          | display name on dashboard                                                                                                                                                                   | alias (subdomain) to "Title case" and replaced whitespace ` ` and underscore `_` with hyphen `-` | string                                                                                                                                                          |
| icon          | <ul><li>Icon from [walkxcode](https://github.com/walkxcode/dashboard-icons) or [selfh.st](https://selfh.st/icons)</li><li>Absolute Icon URL</li><li>Relative path to proxy target</li></ul> | automatic detected                                                                               | <ul><li>#1<br>`@walkxcode/<filename>.png`<br>`@selfhst/<filename>.svg`</li><li>#2<br>`https://example.com/icon.png`</li><li>#3<br>`/path/to/icon.png`</li></ul> |
| url           | override app URL                                                                                                                                                                            | dynamic                                                                                          | Absolute URL                                                                                                                                                    |
| category      | category on dashboard                                                                                                                                                                       | <ul><li>`Docker` for a docker containers</li><li>`Others` otherwise</li><ul>                     | string                                                                                                                                                          |
| description   | a short description shown under app name                                                                                                                                                    | empty                                                                                            | string                                                                                                                                                          |
| widget_config | _reserved (may support widgets in the future)_                                                                                                                                              | null                                                                                             | widget specific                                                                                                                                                 |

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
          icon: "/-/pwa-icons/logo-192.png"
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
    icon: "@selfhst/adguard-home.png"
```
