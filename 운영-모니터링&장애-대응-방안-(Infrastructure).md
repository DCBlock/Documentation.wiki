infra(server, network), on-host services(mysql, postgresql, nginx, apache 등)의 상태 변화를 모니터링하고, 장애시 경보가 가능한 시스템

# Grafana Dashboard + Prometheus Data Source
Grafana Dashboard를 사용하면 다양한 로깅 데이터 소스를 통합하여 모니터링 가능하고,
Prometheus, sensu, zabbix 같은 모니터링 시스템과 연동하여 Grafana Dashboard에 통합 모니터링이 가능한 것이 장점이라 생각한다.

<U>이것은 Prometheus를 사용하기 위한 것인가 Grafana를 사용하기 위한 것인가?</U>

[Grafana Datasource Plugin](https://grafana.com/plugins?type=datasource)
- CloudWatch
- PostgreSQL
- Prometheus
- Prometheus AlertManager
- PRTG
- etc ...

[Grafana App Plugin](https://grafana.com/plugins?type=app)
* Zabbix
* sensu
* etc ...

## Prometheus Architecture [[참고](https://prometheus.io/docs/introduction/overview/)]
![](https://prometheus.io/assets/architecture.png)
Prometheus scrapes metrics from instrumented jobs, either directly or via an intermediary push gateway for short-lived jobs. It stores all scraped samples locally and runs rules over this data to either aggregate and record new time series from existing data or generate alerts. Grafana or other API consumers can be used to visualize the collected data.

## Grafana Dashboard with prometheus
![1](https://prometheus.io/assets/grafana_qps_graph.png)
![2](https://cdn-images-1.medium.com/max/1513/1*kT08JgGMJHmy6fM4x610XQ.png)
![3](https://i.imgur.com/gvP4v5M.png)

## Prometheus vs Zabbix](https://stackshare.io/stackups/prometheus-vs-zabbix)
(많은 사람들이 선택한 이유?)

* Easy to setup
* Easy to extend
* Powerful easy to use monitoring
* Alerts



# ICINGA2 [[참고](https://terrty.net/2016/shinken-vs-sensu-vs-icinga2-vs-zabbix/)]

Icinga is the fork of Nagios, rewritten from scratch in version 2. Opposite to Shinken, it is a good fork with constant updates being made.

## Scalability
General architecture:

![General architecture](https://www.icinga.org/wp-content/uploads/2014/06/icinga2_cluster.png)

Icinga 2 has a well-designed distributed monitoring scheme. Only pitfall I found while setting up the test cluster is the amount of settings related to distribution: It could be overwhelming initially.

## UI
![UI](https://www.icinga.org/wp-content/uploads/2015/10/Screen-Shot-2015-10-02-at-00.11.09.png)

IcingaWeb2 seems like a decent UI with a lot of extension modules for a lot of purposes. From what I’ve seen, it looks most extendable and flexible, yet has all the features you could expect from a monitoring system UI out of the box.

## Drawbacks 
(설치가 복잡하고, Icinga의 모니터링 관점의 이해가 어렵다?)

The only drawback I’ve found so far is a complexity of initial setup. It’s not that easy to understand the Icinga point of view on monitoring if you’re used to having something different like Zabbix.