# Match imgproxy sources to each Dev Container’s Nginx routes

Use the official imgproxy image and set `IMGPROXY_ALLOWED_SOURCES` in each app’s `.devcontainer/docker-compose.yml`. The source URLs come from the Nginx rewrites in `.devcontainer/nginx/default.conf`.

## Pattern

These service blocks use the networks already defined in each Compose file. Nginx sends image requests to `imgproxy:8080`. The allowlist contains the internal URLs that imgproxy fetches.

The examples spell out the effective settings, including defaults that the Dev Containers inherit from their pinned images. Loopback access is disabled. Private addresses are allowed so imgproxy can reach the listed services on the Docker network. The download timeout is five seconds in all three examples.

### CMS

The CMS runs in `devcontainer:3000`. Nginx sends relative image requests there and S3 requests to RustFS.

```yaml
services:
  imgproxy:
    image: ghcr.io/imgproxy/imgproxy:v3.30.1@sha256:3b709e4a0e5e8e0e959b556b7031229202b4b8e7e7d955c517ea7abed68ee34d
    environment:
      IMGPROXY_ALLOWED_SOURCES: http://devcontainer:3000/,http://rustfs:9000/
      IMGPROXY_ALLOW_LOOPBACK_SOURCE_ADDRESSES: "false"
      IMGPROXY_ALLOW_PRIVATE_SOURCE_ADDRESSES: "true"
      IMGPROXY_DOWNLOAD_TIMEOUT: "5"
      IMGPROXY_READ_REQUEST_TIMEOUT: "10"
      IMGPROXY_TIMEOUT: "10"
      IMGPROXY_KEEP_ALIVE_TIMEOUT: "10"
      IMGPROXY_LOG_LEVEL: warn
      IMGPROXY_AUTO_WEBP: "true"
      IMGPROXY_USE_ETAG: "true"
      IMGPROXY_AUTO_AVIF: "true"
      IMGPROXY_PREFERRED_FORMATS: webp,jpeg,gif
    networks:
      - cms_net
    restart: unless-stopped
```

### Blog

The blog serves its own assets on port `8081`. Relative images come from a separate CMS service on port `3000`.

The blog uses variables in `proxy_pass` to build each imgproxy URL. Set Docker DNS in the Nginx `server` block so those requests can resolve `imgproxy`. Without it, Nginx can return 502 even when the imgproxy health check passes.

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
resolver_timeout 5s;
```

```yaml
services:
  imgproxy:
    image: ghcr.io/imgproxy/imgproxy:v4.0.5@sha256:ecc8ac5d3350a96a6c0fdd431b785736bc0a1369c505037020b99490de752693
    environment:
      IMGPROXY_ALLOWED_SOURCES: http://devcontainer:8081/,http://cms:3000/,http://rustfs:9000/
      IMGPROXY_ALLOW_LOOPBACK_SOURCE_ADDRESSES: "false"
      IMGPROXY_ALLOW_PRIVATE_SOURCE_ADDRESSES: "true"
      IMGPROXY_DOWNLOAD_TIMEOUT: "5"
      IMGPROXY_READ_REQUEST_TIMEOUT: "5"
      IMGPROXY_TIMEOUT: "5"
      IMGPROXY_KEEP_ALIVE_TIMEOUT: "5"
      IMGPROXY_LOG_LEVEL: warn
      IMGPROXY_AUTO_WEBP: "true"
      IMGPROXY_ETAG_ENABLED: "true"
      IMGPROXY_AUTO_AVIF: "true"
      IMGPROXY_PREFERRED_FORMATS: webp,jpeg,gif
    networks:
      - blog_net
    restart: unless-stopped
```

### Root website

The root website serves its own assets on port `8080`. Its CMS and RustFS sources match the blog’s.

```yaml
services:
  imgproxy:
    image: ghcr.io/imgproxy/imgproxy:v4.0.5@sha256:ecc8ac5d3350a96a6c0fdd431b785736bc0a1369c505037020b99490de752693
    environment:
      IMGPROXY_ALLOWED_SOURCES: http://devcontainer:8080/,http://cms:3000/,http://rustfs:9000/
      IMGPROXY_ALLOW_LOOPBACK_SOURCE_ADDRESSES: "false"
      IMGPROXY_ALLOW_PRIVATE_SOURCE_ADDRESSES: "true"
      IMGPROXY_DOWNLOAD_TIMEOUT: "5"
      IMGPROXY_READ_REQUEST_TIMEOUT: "5"
      IMGPROXY_TIMEOUT: "5"
      IMGPROXY_KEEP_ALIVE_TIMEOUT: "5"
      IMGPROXY_LOG_LEVEL: warn
      IMGPROXY_AUTO_WEBP: "true"
      IMGPROXY_ETAG_ENABLED: "true"
      IMGPROXY_AUTO_AVIF: "true"
      IMGPROXY_PREFERRED_FORMATS: webp,jpeg,gif
    networks:
      - root_website_net
    restart: unless-stopped
```

### Defaults in the pinned images

- **CMS** uses [v3.30.1](https://github.com/imgproxy/imgproxy/blob/v3.30.1/config/config.go#L234-L240). The request read, processing and keep-alive timeouts default to ten seconds. Set `IMGPROXY_USE_ETAG` explicitly because [ETags default to off](https://github.com/imgproxy/imgproxy/blob/v3.30.1/config/config.go#L356).
- **Blog and root website** use v4.0.5. [`IMGPROXY_ETAG_ENABLED` defaults to true](https://github.com/imgproxy/imgproxy/blob/v4.0.5/httpheaders/conditionalheaders/config.go#L31). Keep the three [server timeouts](https://github.com/imgproxy/imgproxy/blob/v4.0.5/server/config.go#L71-L73) at five seconds. Use [integer seconds](https://github.com/imgproxy/imgproxy/blob/v4.0.5/env/parsers.go#L54-L61) such as `"5"`.

## Anti-pattern

Copying the blog’s allowlist to the root website changes just one port.

```yaml
services:
  imgproxy:
    environment:
      IMGPROXY_ALLOWED_SOURCES: http://devcontainer:8081/,http://cms:3000/,http://rustfs:9000/
```

For `/cdn/image/root-website/640/logo.png`, Nginx asks imgproxy to fetch `http://devcontainer:8080/logo.png`. The copied list excludes that URL. CMS and RustFS images still work, so check a local asset too.
