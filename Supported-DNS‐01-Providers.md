# Supported DNS-01 Providers

- [Supported DNS-01 Providers](#supported-dns-01-providers)
  - [Cloudflare](#cloudflare)
  - [CloudDNS](#clouddns)
  - [DuckDNS](#duckdns)
  - [OVHCloud](#ovhcloud)
  - [Implement other DNS providers](#implement-other-dns-providers)

## Cloudflare

```yaml
autocert:
    provider: cloudflare
    options:
        auth_token:
```

`auth_token` your zone API token

Follow [this guide](https://cloudkul.com/blog/automcatic-renew-and-generate-ssl-on-your-website-using-lego-client/) to create a new token with `Zone.DNS` read and edit permissions

## CloudDNS

```yaml
autocert:
    provider: clouddns
    options:
        client_id:
        email:
        password:
```

## DuckDNS

```yaml
autocert:
    provider: duckdns
    options:
        token:
```

Tested by [earvingad](https://github.com/earvingad)

## OVHCloud

```yaml
autocert:
    provider: ovh
    options:
        api_endpoint:
        application_key:
        application_secret:
        consumer_key:
        oauth2_config:
            client_id:
            client_secret:
```

_Note, `application_key` and `oauth2_config` **CANNOT** be used together_

-   `api_endpoint`: Endpoint URL, or one of
    -   `ovh-eu`,
    -   `ovh-ca`,
    -   `ovh-us`,
    -   `kimsufi-eu`,
    -   `kimsufi-ca`,
    -   `soyoustart-eu`,
    -   `soyoustart-ca`
-   `application_secret`
-   `application_key`
-   `consumer_key`
-   `oauth2_config`: Client ID and Client Secret
    -   `client_id`
    -   `client_secret`

## Implement other DNS providers

**CloudDNS** as an example

1. Fork this repo, modify [internal/autocert/constants.go](https://github.com/yusing/go-proxy/blob/v0.7/internal/autocert/constants.go)

   ```go
   var providersGenMap = map[string]ProviderGenerator{
     "cloudflare": providerGenerator(cloudflare.NewDefaultConfig, cloudflare.NewDNSProviderConfig),
     // add here, e.g.
     "clouddns": providerGenerator(clouddns.NewDefaultConfig, clouddns.NewDNSProviderConfig),
   }
   ```

2. Go to [https://go-acme.github.io/lego/dns/clouddns](https://go-acme.github.io/lego/dns/clouddns/) and check for required config

3. Build GoDoxy with `make build`

4. Set required config in `config.yml` `autocert.options` section

   ```shell
   # From https://go-acme.github.io/lego/dns/clouddns/
   CLOUDDNS_CLIENT_ID=bLsdFAks23429841238feb177a572aX \
   CLOUDDNS_EMAIL=you@example.com \
   CLOUDDNS_PASSWORD=b9841238feb177a84330f \
   lego --email you@example.com --dns clouddns --domains my.example.org run
   ```

   Should turn into:

   ```yaml
   autocert:
     ...
     options:
       client_id: bLsdFAks23429841238feb177a572aX
       email: you@example.com
       password: b9841238feb177a84330f
   ```

5. Run with `GOPROXY_NO_SCHEMA_VALIDATION=1` and test if it works
6. Commit and create pull request

