# Демонстрации управления ресурсами в Kubernetes

- `k8s/resources-demo` — namespace с ручными манифестами для requests/limits, `LimitRange`, `ResourceQuota`, стресс‑пода и попытки превысить квоты.
- `k8s/hpa-demo` — включённый `metrics-server`, деплой `php-apache`, сервис, HPA (2–7 реплик) и под‑нагрузчик для проверки scale up/down.

Применяйте нужные YAML из каталога `k8s/` в указанной последовательности, чтобы воспроизвести лабораторные шаги.

