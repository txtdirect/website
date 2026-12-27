+++
fragment = "item"
date = "2020-01-23"
weight = 100
background = "secondary"
align = "center"

title = "Redirect Types"
subtitle = "List of supported redirect types"
+++

| Type Name | Type Description |
| :--- | :--- |
| www | Redirect all requests to "www"-subdomain |
| host | Redirect to host provided in TXT record |
| path | Enable path based redirects |
| gometa | Enable Go package meta/vanity redirects |
| dockerv2 | Redirect to docker registry or image provided in TXT record |
| proxy | Proxy the request to endpoint provided in TXT record |
