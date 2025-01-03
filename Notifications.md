# Notification

## Prerequisites

To enable notification, complete `providers.notification` section in `config.yml`

```yaml
notification:
  - name: gotify
    provider: gotify
    url: https://gotify.my.site
    token: abcdef.12345
  - name: discord
    provider: webhook
    url: https://discord.com/api/webhooks/...
    template: discord
```

## Gotify Fields

| Field    | Description          | Required | Allowed values |
| -------- | -------------------- | -------- | -------------- |
| name     | name of the provider | Yes      |                |
| provider |                      | Yes      | `gotify`       |
| url      | gotify URL           | Yes      | Full URL       |
| token    | gotify token         | Yes      |                |

## Webhook provider

### Webhook Fields

| Field      | Description            | Required                       | Allowed values   |
| ---------- | ---------------------- | ------------------------------ | ---------------- |
| name       | name of the provider   | Yes                            |                  |
| provider   |                        | Yes                            | `webhook`        |
| url        | webhook URL            | Yes                            | Full URL         |
| template   | webhook template       | No                             | empty, `discord` |
| token      | webhook token          | No                             |                  |
| payload    | webhook payload        | No **(if `template` is used)** | valid json       |
| method     | webhook request method | No                             | `GET POST PUT`   |
| mime_type  | mime type              | No                             |                  |
| color_mode | color mode             | No                             | `hex` `dec`      |

### Available payload variables

| Variable | Description                 | Format                               |
| -------- | --------------------------- | ------------------------------------ |
| $title   | message title               | json string                          |
| $message | message in markdown format  | json string                          |
| $fields  | extra fields in json format | json object                          |
| $color   | embed color by `color_mode` | `0xff0000` (hex) or `16711680` (dec) |
