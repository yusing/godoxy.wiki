# Rule based routing

**Experimental, current available on nightly image `yusing/godoxy-nightly`**

## Fields

Rule has the following fields:

- `name` - rule name _(required)_
- `on` - trigger condition _(required, except `name=default`)_
- `do` - actions _(required)_

## Behaviors

- When no rule matches, `default` rule will be executed
- When no rule matches and `default` rule is not defined, request will be passed to reverse proxy
- When `do` is set to `bypass`, request will be passed to reverse proxy

## Syntax

Like in linux shell, values that contains spaces and quotes should be quoted or escaped, i.e.

```bash
header Some-Header "foo bar"     # foo bar
header Some-Header 'foo bar'     # foo bar
header Some-Header foo\ bar      # foo bar
header Some-Header 'foo \"bar\"' # foo "bar"
```

Supported escape sequences:

- `\n` - new line
- `\t` - tab
- `\r` - return
- `\\` - backslash
- `\"` - double quote
- `\'` - single quote
- `\ ` - space

### On

Conditions seperated by:
- `|` will be considered as **OR**
- lines will be considered as **AND**

```plain
<condition> <args> [ | <condition> <args>...]
```

Conditions:

| Condition | Arguments        | Description                                          |
| --------- | ---------------- | ---------------------------------------------------- |
| header    | `<name> <value>` | match when request header `<name>` equals `<value>`  |
| query     | `<name> <value>` | match when query parameter `<name>` equals `<value>` |
| cookie    | `<name> <value>` | match when cookie `<name>` equals `<value>`          |
| form      | `<name> <value>` | match when form value `<name>` equals `<value>`      |
| postform  | `<name> <value>` | match when form value `<name>` equals `<value>`      |
| method    | `<method>`       | match when request method equals `<method>`          |
| path      | `<path>`         | match when request path equals `<path>`              |
| remote    | `<ip \| cidr>`   | match when client IP matches `<ip>` or `<cidr>`      |

`postform` vs `form`:

They both returns the first value for the named component of

- `postform` has the precedence order:
  1. `application/x-www-form-urlencoded` form body (`POST`, `PUT`, `PATCH` only)
  2. query parameters (always)
  3. `multipart/form-data` form body (always)

- `form`: the `POST`, `PUT`, or `PATCH` request body

### Do

- Actions are executed in order
- Actions that returns afterwards must be the last action, e.g.:
  ```yaml
  # invalid
  on: method GET
  do: |
    serve /static/index.html
    serve /static/404.html
  # invalid
  on: method GET
  do: |
    redirect /foo/bar
    serve /static/index.html
  # valid
  on: method GET
  do: |
    rewrite / /index.html
    serve /static
  ```

Actions:

| Action   | Arguments        | Returns | Description                                               |
| -------- | ---------------- | ------- | --------------------------------------------------------- |
| rewrite  | `<from> <to>`    | false   | rewrite request path from `<from>` to `<to>`              |
| serve    | `<path>`         | true    | serve static files / directory from `<path>`              |
| proxy    | `<target>`       | true    | proxy request to `<target>`                               |
| redirect | `<url \| path>`  | true    | redirect request to absolute `<url>` or relative `<path>` |
| error    | `<status> <msg>` | true    | respond with status code `<status>` and `<msg>`           |
| bypass   |                  | true    | pass request to reverse proxy                             |

## Examples

```yaml
# docker compose
services:
  app:
    container_name: goaccess
    ...
    labels:
      proxy.goaccess.rules: |
        - name: block POST and PUT requests
          on: method POST | method PUT
          do: error 403 "Not allowed"
        - name: websocket
          on: |
            header Connection Upgrade
            header Upgrade websocket
          do: bypass
        - name: default
          do: |
            rewrite / /report.html
            serve /tmp/access

# include file
goaccess:
  rules:
    - name: websocket
      on: |
        header Connection Upgrade
        header Upgrade websocket
      do: bypass
    - name: default
      do: |
        rewrite / /report.html
        serve /tmp/access

# config.yml
# same as above, under `entrypoint` section
entrypoint:
  rules:
    ...
```