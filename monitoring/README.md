# Мониторинг Docker Desktop

Запускайте только на изолированном учебном стенде с Linux-контейнерами. cAdvisor работает в привилегированном режиме и имеет доступ к файловой системе Docker.

Из каталога monitoring выполните `docker compose config --quiet`, затем `docker compose up -d`. Проверьте http://127.0.0.1:19090/targets. Откройте http://127.0.0.1:13000, смените начальный пароль Grafana и импортируйте dashboard.json. Источник Prometheus подключается автоматически. Метрики VM относятся к Linux-среде Docker Desktop.

Для проверки отказа выполните `docker compose stop node-exporter`, дождитесь двух опросов и выполните `docker compose start node-exporter`. Завершите работу командой `docker compose down` без удаления томов.
