+++
fragment = "item"
date = "2020-01-23"
weight = 100
background = "secondary"
align = "center"

title = "Prometheus Metrics"
subtitle = "List of metrics and their required labels"
+++

| Metric Name | [Metric Labels](#metrics-labels) | Metric Description |
| :--- | :--- | :--- |
| txtdirect_redirect_count_total | {host} | Total requests per host |
| txtdirect_redirect_status_count_total | {host, status} | Total returned statuses per host |
| txtdirect_redirect_type_count_total | {host, type} | Total requests for each host based on type |
| txtdirect_fallback_type_count_total | {host, type, fallback} | Total fallbacks triggered for each type |
| txtdirect_redirect_path_count_total | {host, path} | Total redirects per path for each host |
