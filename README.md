# Лабораторна робота №1 — Контейнеризація додатків

Docker: власні образи, відокремлені контейнери, переадресація портів, docker-compose.

## Структура

| Каталог     | Зміст                                                        |
|-------------|--------------------------------------------------------------|
| `python/`   | Dockerfile образу `mypython:latest` (інтерпретатор Python 3.6) |
| `fortune/`  | Dockerfile образу `fortune:latest` (fortune + fortunes-min)  |
| `todo-app/` | Node.js Todo-застосунок, Dockerfile та `docker-compose.yml`  |

## Запуск

```bash
docker build -t mypython:latest python
docker run -it mypython:latest

docker build -t fortune:latest fortune
docker run fortune:latest

docker run -d -p 5050:80 --name myhttpd httpd

cd todo-app
docker compose up --build
```

Todo-застосунок: http://localhost:8080
