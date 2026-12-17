# DevOps Monitoring — ПР №14

Мониторинг Ubuntu Server и Docker-контейнеров.

## Компоненты

- Prometheus
- Grafana
- Node Exporter
- cAdvisor
- Python demo container

## Запуск

В каталоге monitoring на учебной Linux VM:

    sudo docker compose up -d
    sudo docker compose ps

Доступ к Prometheus (9090) и Grafana (3000)
организуется через SSH-туннель.

Дашборд импортируется из dashboard.json.

## Остановка

    sudo docker compose down

Именованные тома сохраняют метрики и настройки Grafana.
Пароли и содержимое томов в Git не публикуются.
