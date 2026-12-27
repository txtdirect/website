+++
fragment = "content"
weight = 300
background = "light"

title = "Options"
subtitle = "Configure behavior per domain in DNS TXT records and per instance in your server config"
+++

### TXT Record Options

Declare routing rules inside semicolon-delimited `_redirect.<domain>` `TXT` records. See the full [Specification](/docs/specification/) and [Placeholders](/docs/placeholders/) reference for details.

| Field | Applies to | Description | Example |
| :--- | :--- | :--- | :--- |
| `v=` | All (required) | Specification version (`txtv0`) | `v=txtv0` |
| `type=` | All (default `host`) | Handler type: `host`, `path`, `gometa`, `dockerv2`, `git`, or `proxy` | `type=host` |
| `to=` | All | Destination URL, registry, repository, or upstream; supports placeholders | `to=https://example.com/{path}` |
| `code=` | `host`, `path` | HTTP redirect status code (`301` permanent with `Cache-Control`, or `302` default) | `code=301` |
| `root=` | `path`, `dockerv2` | Fallback URL when the root path `/` is requested | `root=https://example.com` |
| `website=` | `dockerv2`, `git`, `gometa` | Fallback URL for non-CLI browser traffic | `website=https://about.example.com` |
| `from=` | `path` | Simplified path ordering pattern for subzone lookup | `from=/$2/$1` |
| `re=` | `path` | Custom regex (including named groups) or `re=record` for numbered subzone regexes | `re=record` |
| `vcs=` | `gometa` | Version control system: `git` (default), `hg`, `svn`, `bzr`, or `fossil` | `vcs=git` |
| `use=` | All | Delegate lookup to one or more upstream `_redirect.*` zones | `use=_redirect.shared.example.com` |
| `ref=` | All | Forward request host as `Referer` header when none is present (`true` or `false`) | `ref=true` |
| `>Header=` | All | Add percent-encoded HTTP response headers (inherited by chained `path` records) | `>Strict-Transport-Security=max-age%3D31536000` |

### Server Configuration Options

When self-hosting TXTDirect, configure it inside a `txtdirect { ... }` block in your Caddyfile. See [Configuration](/docs/config/) for complete examples.

| Option | Description | Example |
| :--- | :--- | :--- |
| `enable` / `disable` | Enable or disable handler types (`host`, `path`, `gometa`, `dockerv2`, `git`, `proxy`, `www`); defaults to `host`, `path`, `gometa`, `www` | `enable host path gometa dockerv2` |
| `redirect` | Global [fallback](/docs/config/fallback/) URL when no record or fallback rule matches | `redirect https://example.com` |
| `resolver` | Custom DNS resolver address (`host:port`) instead of the system resolver | `resolver 127.0.0.1:5353` |
| `logfile` | Log output: `stdout`, `stderr`, a rotated file path, or omitted to discard | `logfile stdout` |
| `prometheus` | Export [Prometheus metrics](/docs/config/prometheus-metrics/) with optional `address`, `path`, and path whitelist | `prometheus { address :9180 }` |
| `qr` | Serve on-demand [QR codes](/docs/config/qr/) on `?qr` requests with optional `size`, `background`, and `foreground` | `qr { size 512 }` |

### Deployment Options

- **Hosted Service (`txtd.io`)**: Point subdomains via `CNAME` to `txtd.io` (`host` and `path`), `gometa.txtd.io`, `docker.txtd.io`, `git.txtd.io`, or `proxy.txtd.io` (or apex `A`/`AAAA` records) — see [Hosted Service](/hosted/) and [Hosted Docs](/docs/hosted/).
- **Self-Hosted**: Run TXTDirect as a Go binary, Docker container, or Caddy plugin with full control over resolvers, metrics, and logging — see [Getting Started](/docs/getting-started/).
