# monitoring

Учебный стек мониторинга практической работы №14 (дисциплина «Инструменты девопс»): Prometheus, Grafana, Node Exporter, cAdvisor и контейнер для контролируемой нагрузки.

## Состав

- `compose.yml` — четыре службы мониторинга и контейнер `monitoring-demo`; данные хранятся в именованных томах `prometheus-data` и `grafana-data`;
- `prometheus.yml` — три задания сбора: `prometheus` (127.0.0.1:9090), `node` (127.0.0.1:9100), `cadvisor` (127.0.0.1:18080); интервал 15 с, хранение 7 суток / 1 ГБ;
- `datasources.yml` — provisioning источника Prometheus в Grafana с фиксированным `uid: prometheus-lab`;
- `dashboard.json` — экспортированный дашборд «DevOps VM» с пятью панелями (VM CPU, VM RAM, Container CPU, Container RAM, Targets).

## Запуск на VM

Все службы слушают только 127.0.0.1 VM; доступ с управляющего узла через SSH-туннель.

```bash
mkdir -p ~/monitoring && cd ~/monitoring
# положить compose.yml, prometheus.yml, datasources.yml
sudo docker compose config -q
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep -E ':(3000|9090|9100|18080)\b'
```

Туннель с управляющего узла:

```bash
ssh -i ~/.ssh/devops_vm -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:9090:127.0.0.1:9090 \
  -L 127.0.0.1:3000:127.0.0.1:3000 devops@<адрес-VM>
```

Grafana: http://127.0.0.1:3000 (первый вход admin/admin, затем сменить пароль). Prometheus: http://127.0.0.1:9090. Импорт `dashboard.json`: Dashboards → Import.

## Ограничения

- Порты мониторинга не должны публиковаться в интернет: конфигурация рассчитана на выделенную учебную VM.
- cAdvisor работает с `privileged: true` и имеет доступ к Docker-каталогам; это требование cAdvisor, а не временный обход.
- Пароли и содержимое Docker-томов в репозиторий не входят; `dashboard.json` содержит только запросы и настройки визуализации.
