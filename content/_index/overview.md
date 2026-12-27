+++
fragment = "content"
weight = 50
background = "white"

title = "What is TXTDirect?"
subtitle = "HTTP redirects and routing configured directly in standard DNS TXT records"
+++

**TXTDirect** is an open-source HTTP redirect and routing engine—built as a [Caddy](https://caddyserver.com) plugin and also available as a hosted service at `txtd.io`—powered by an open DNS `TXT` record specification (`txtv0`).

Instead of storing redirect rules in a third-party dashboard or relying on proprietary DNS extensions (`ALIAS`/`ANAME` records or CNAME flattening), you point your domain to a TXTDirect instance (`CNAME`, `A`, or `AAAA`) and declare your routing rules in standard `_redirect.<domain>` `TXT` records inside your own DNS zone.

### How It Works

Add a record pointing your domain to TXTDirect alongside a `_redirect` `TXT` record that defines the rule:

```
www.example.com             3600 IN CNAME  txtd.io.
_redirect.www.example.com   3600 IN TXT    "v=txtv0;type=host;code=301;to=https://about.example.com"
```

When a request arrives, TXTDirect queries `_redirect.<host>` via DNS and applies the redirect, vanity handler, or proxy rule—keeping your data in DNS so you can switch between the [hosted service](/hosted/) and a self-hosted instance at any time.
