+++
fragment = "content"
weight = 400

title = "Gometa"

[sidebar]
  mobile_order = "top"
  enable = true
+++

**Go package vanity redirect**
_pkg.example.com -> github.com/some/repo_

```
pkg.example.com               3600 IN CNAME  txtdirect.example.com.
_redirect.pkg.example.com     3600 IN TXT    "v=txtv0;type=gometa;to=https://github.com/some/repo"
```
