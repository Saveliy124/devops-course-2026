# Мониторинг devops-vm

Prometheus опрашивает себя, Node Exporter и cAdvisor каждые 15 секунд. Grafana подключается к provisioned-источнику `prometheus-lab`. Все четыре порта слушают loopback самой VM. С управляющего узла используйте SSH-туннель к 9090 и 3000.

1. Поместите файлы в `~/monitoring` на учебной VM. Создайте уникальный пароль Grafana в локальном файле `.grafana-admin`. Файл должен быть доступен UID 472 внутри Grafana и закрыт для остальных.
2. Выполните `docker compose config -q`. Запустите проверку Prometheus через `docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml`.
3. Выполните `docker compose up -d` и проверьте `docker compose ps`, Prometheus Targets и доступ к Grafana.
4. Импортируйте `dashboard.json` в Grafana через импорт классического дашборда. Подождите несколько интервалов опроса.

Именованные тома сохраняются после `docker compose down`. Для учебной проверки отказа экспортёра используйте `docker compose stop node-exporter` и `docker compose start node-exporter`.
