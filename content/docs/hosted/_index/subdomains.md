+++
fragment = "item"
date = "2020-01-23"
weight = 400
background = "secondary"
align = "center"

title = "txtd.io Subdomains"
subtitle = "List of subdomains for each type that you can use in `CNAME` and `A` records"
+++

| URI | Description | Type Specification |
| :--- | :--- | :--- |
| txtd.io | General - Used for `host` and `path` types | [**host** - **path**](/docs/specification/) |
| docker.txtd.io | dockerv2 - Redirect Docker CLI requests to a docker image or registry | [**dockerv2**](/docs/specification/#dockerv2-type) |
| git.txtd.io | git - Redirect requests to a git repository | [**git**](/docs/specification/#git-type) |
| gometa.txtd.io | gometa - Vanity URI for Go packages | [**gometa**](/docs/specification/#gometa-type) |
| proxy.txtd.io | proxy - Proxy requests to a custom upstream | [**proxy**](/docs/specification/#proxy-type-experimental) |
