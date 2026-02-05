---
theme: apple-basic
colorSchema: light
background: https://images.unsplash.com/photo-1605745341112-85968b19335b?w=1920
class: text-center
highlighter: shiki
lineNumbers: true
info: |
  ## CI/CD: Docker, Docker Compose и GitHub Actions
  
  Лекция 2 - Контейнеризация и автоматизация
drawings:
  persist: false
transition: slide-left
title: Docker, Docker Compose и GitHub Actions
mdc: true
---

# Лекция 2

---
layout: default
---

# Что такое контейнеризация?

<div class="grid grid-cols-2 gap-4">

<div>

## Виртуализация (VM)

```
┌─────────────────────┐
│   App A   │  App B  │
├───────────┴─────────┤
│   Guest OS          │
├─────────────────────┤
│   Hypervisor        │
├─────────────────────┤
│   Host OS           │
├─────────────────────┤
│   Hardware          │
└─────────────────────┘
```

- Полная изоляция ОС
- Большой размер
- Долгий запуск
- Высокое потребление ресурсов
</div>

<div>

## Контейнеризация

```
┌─────────────────────┐
│   App A   │  App B  │
├───────────┴─────────┤
│   Container Runtime │
├─────────────────────┤
│   Host OS           │
├─────────────────────┤
│   Hardware          │
└─────────────────────┘
```

- Изоляция процессов
- Малый размер
- Быстрый запуск
- Эффективное использование ресурсов
</div>

</div>

---
layout: center
class: text-center
---

# Архитектура Docker

```mermaid
graph LR
    A[Docker Client<br/>docker build<br/>docker run] -->|REST API| B[Docker Daemon<br/>dockerd]
    B --> C[Images]
    B --> D[Containers]
    B --> E[Networks]
    B --> F[Volumes]
    B <-->|pull/push| G[Docker Registry<br/>Docker Hub]
    
    style B fill:#2496ED,color:#fff
    style G fill:#2496ED,color:#fff
```


---

# Основные понятия Docker

<div class="grid grid-cols-2 gap-8">

<div>

## Image (Образ) 📦

- Read-only шаблон
- Содержит компоненты ОС, код, зависимости
- Слоистая структура (layers)
- Версионируется (tags)

```bash
# Примеры образов
nginx:alpine
node:18-slim
postgres:15
```
</div>

<div>

## Container (Контейнер) 🏃

- Исполняемый экземпляр образа
- Изолированный процесс
- Можно запустить много контейнеров
- Не сохраняет данные по умолчанию

```bash
# Жизненный цикл
create → start → run → stop → rm
```
</div>

</div>

---

# Установка Docker

<div class="grid grid-cols-3 gap-4">

<div>

## Windows 🪟

1. Включить WSL2
2. Скачать Docker Desktop
3. Установить

```bash
# Проверка
docker --version
docker run hello-world
```
</div>

<div>

## macOS 🍎

1. Скачать Docker Desktop
2. Установить

Или через Homebrew:

```bash
brew install --cask docker
```
</div>

<div>

## Linux 🐧

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install docker.io

sudo usermod -aG docker $USER
```

</div>

</div>

---

# Docker Hub 

## Что это?

- Центральный репозиторий Docker образов
- **Миллионы** готовых образов
- Официальные и community образы
- Бесплатные публичные репозитории

## Вход с терминала

```bash
docker login
# Ввести username и password
```
---
layout: two-cols
---

# Первая команда: docker run

```bash
docker run hello-world
```

## Что происходит?

1. **Проверка локально**: есть ли образ?
2. **Pull**: скачивание с Docker Hub
3. **Create**: создание контейнера
4. **Start**: запуск контейнера
5. **Run**: выполнение команды
6. **Exit**: завершение
::right::

```bash
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c1ec31eb5944: Pull complete 
Digest: sha256:4bd78111b6914a99dbc560e6a20eab57ff6655aea4a80c50b0c5491968cbc2e6
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears 
to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image 
    from the Docker Hub.
 3. The Docker daemon created a new container from 
    that image which runs the executable that produces 
    the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker 
    client, which sent it to your terminal.
```
---

# Базовые команды Docker

<div class="grid grid-cols-2 gap-4">

<div>

## Управление образами

```bash
# Список локальных образов
docker images
docker image ls

# Скачать образ
docker pull nginx:alpine

# Удалить образ
docker rmi nginx:alpine

# Очистка неиспользуемых образов
docker image prune
```

</div>

<div>

## Управление контейнерами

```bash
# Список запущенных
docker ps

# Все контейнеры
docker ps -a

# Запустить контейнер
docker start <container_id>

# Остановить
docker stop <container_id>

# Удалить
docker rm <container_id>
```

</div>

</div>

---

# Запуск nginx контейнера

```bash
docker run -d -p 8080:80 --name my-nginx nginx:alpine
```

## Флаги и параметры

- `-d` (--detach) - запуск в фоновом режиме
- `-p 8080:80` - маппинг портов (host:container)
- `--name my-nginx` - имя контейнера
- `nginx:alpine` - образ и тег

## Проверка

```bash
docker ps
# Открыть браузер: http://localhost:8080
```

## Остановка

```bash
docker stop my-nginx
docker rm my-nginx
```
---

# Логи и exec в контейнер

<div class="grid grid-cols-2 gap-4">

<div>

## Просмотр логов

```bash
# Все логи
docker logs my-nginx

# Последние 10 строк
docker logs --tail 10 my-nginx

# Follow (в реальном времени)
docker logs -f my-nginx

# С timestamps
docker logs -t my-nginx
```

</div>

<div>

## Exec - выполнение команд

```bash
# Интерактивный shell
docker exec -it my-nginx sh

# Одиночная команда
docker exec my-nginx ls -la /etc/nginx

# Проверка процессов
docker exec my-nginx ps aux
```

**Внутри контейнера:**

```bash
# Исследование
cd /usr/share/nginx/html
cat index.html
exit  # выход из контейнера
```
</div>

</div>

---

# Volumes - persistence данных

## Проблема

Контейнеры теряют данные при останове или удалении

## Решение: Docker Volumes

**3 типа:**

1. **Named Volumes** - управляются Docker
2. **Bind Mounts** - пути хостовой ОС
3. **tmpfs** - в памяти (временные)
---
layout: two-cols
---

# Named Volumes

```bash
# Создать volume
docker volume create mydata

# Использовать
docker run -v mydata:/data alpine \
  sh -c "echo 'Hello' > /data/file.txt"

# Проверка в другом контейнере
docker run -v mydata:/data alpine \
  cat /data/file.txt
# Output: Hello

# Список volumes
docker volume ls

# Удалить volume
docker volume rm mydata
```

::right::

# Bind Mounts

```bash
# Монтировать текущую директорию
docker run -v $(pwd):/app \
  -w /app node:18 \
  npm install

# Разработка с live reload
docker run -d \
  -p 3000:3000 \
  -v $(pwd)/src:/app/src \
  my-react-app

# Windows
docker run -v %cd%:/app ...

# PowerShell
docker run -v ${PWD}:/app ...
```
---

# Docker Networks

## Типы сетей

- **bridge** (default) - для одного хоста
- **host** - без изоляции
- **none** - без сети

```bash
# Создать сеть
docker network create my-network

# Запустить контейнеры в сети
docker run --network my-network --name app1 nginx
docker run --network my-network --name app2 alpine ping app1

# Список сетей
docker network ls
```

---

# Что такое Dockerfile?


Текстовый файл с инструкциями для автоматизированной сборки образа

## Преимущества

- 📝 **Декларативность** - описываем желаемое состояние
- 🔄 **Воспроизводимость** - одинаковый результат
- 📚 **Version Control** - храним в Git as a Code 

## Пример

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["node", "server.js"]
```
---

# Структура Dockerfile

<div class="grid grid-cols-2 gap-4">

<div>

## Основные инструкции

- `FROM` - базовый образ
- `WORKDIR` - рабочая директория
- `COPY` / `ADD` - копирование файлов
- `RUN` - выполнение команд при сборке
- `ENV` - переменные окружения
- `EXPOSE` - документирование портов
- `CMD` / `ENTRYPOINT` - команда запуска
</div>

<div>

## Важные принципы

1. **Порядок имеет значение**
2. **Каждая инструкция = новый слой**
3. **Кэширование слоев оптимизирует сборку**
4. **От редких изменений к частым**

```dockerfile
# ❌ Плохо
COPY . .
RUN npm install

# ✅ Хорошо
COPY package*.json ./
RUN npm install
COPY . .
```
</div>

</div>

---

# FROM - базовый образ

```dockerfile
# Официальный образ с Docker Hub
FROM node:18-alpine
# Конкретная версия
FROM ubuntu:22.04
# Минимальный образ
FROM alpine:3.18
# Пустой образ (для статических binary)
FROM scratch
```

## Выбор базового образа

| Тег | Размер | Использование |
|-----|--------|---------------|
| `node:18-alpine` | ~170 MB | Production |
| `node:18-slim` | ~240 MB | Balance |
| `node:18` | ~900 MB | Development |
---

# WORKDIR, COPY, ADD

<div class="grid grid-cols-2 gap-4">

<div>

## WORKDIR

```dockerfile
# Устанавливает рабочую директорию
WORKDIR /app

# Создается автоматически если нет
# Все последующие команды 
# выполняются в /app
```

## COPY

```dockerfile
# Простое копирование
COPY package.json ./
COPY src/ ./src/

# Glob patterns
COPY package*.json ./

# Все файлы
COPY . .

# С правами
COPY --chown=node:node . .
```
</div>

<div>

## ADD (расширенный COPY)

```dockerfile
# Тоже что и COPY
ADD package.json ./

# + Auto-extract archives
ADD archive.tar.gz /app/

# + Скачивание по URL
ADD https://example.com/file.txt /app/
```

## COPY vs ADD

**Рекомендация:** используйте `COPY`

**ADD** только для URL и архивов

**COPY** для всего остального - проще и предсказуемее
</div>

</div>

---

# RUN - выполнение команд

```dockerfile
RUN apt-get update
RUN ["apt-get", "update"]

RUN apt-get update && \
    apt-get install -y \
        curl \
        vim \
        git \
    && rm -rf /var/lib/apt/lists/*
```


```dockerfile
# ❌ Плохо - много слоев
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y vim
RUN rm -rf /var/lib/apt/lists/*

# ✅ Хорошо - один слой и чистка
RUN apt-get update && \
    apt-get install -y curl vim && \
    rm -rf /var/lib/apt/lists/*
```
---

# ARG - аргументы сборки

```dockerfile
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine

ARG BUILD_DATE
ARG VERSION=1.0.0

ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y curl

RUN echo "Building version: ${VERSION}"
```

## CLI

```bash
# Переопределение аргументов
docker build --build-arg NODE_VERSION=20 .
docker build --build-arg VERSION=2.0.0 .

# Множественные аргументы
docker build \
  --build-arg NODE_VERSION=20 \
  --build-arg VERSION=2.0.0 \
  .
```

---

# ENV - переменные окружения

```dockerfile
# Простое присваивание
ENV NODE_ENV=production

# Множественные переменные
ENV NODE_ENV=production \
    PORT=3000 \
    API_URL=https://api.example.com

# Использование переменных
ENV APP_HOME=/app
WORKDIR $APP_HOME
```

## Переопределение при запуске

```bash
# При запуске контейнера
docker run -e NODE_ENV=development myapp
docker run --env-file .env myapp

# В docker-compose
environment:
  - NODE_ENV=production
  - PORT=3000
```

---

# ARG vs ENV

<div class="grid grid-cols-2 gap-4">

<div>

## ARG (Build-time)

```dockerfile
ARG VERSION=1.0
RUN echo "Build: ${VERSION}"
```

**Использование:**
- Версии базовых образов
- Параметры сборки
- Условная логика при сборке


</div>

<div>

## ENV (Runtime)

```dockerfile
ENV VERSION=1.0
CMD echo "Runtime: ${VERSION}"
```

**Использование:**
- Конфигурация приложения
- Пути и URL
- Настройки окружения


</div>

</div>

## Комбинирование ARG и ENV

```dockerfile
ARG NODE_ENV=production
ENV NODE_ENV=${NODE_ENV}
# ARG → ENV для использования в runtime
```

---

# EXPOSE и CMD

<div class="grid grid-cols-2 gap-4">

<div>

## EXPOSE

```dockerfile
# Документирование порта
EXPOSE 3000

# Множественные порты
EXPOSE 3000 8080

# С протоколом
EXPOSE 3000/tcp
EXPOSE 53/udp
```

⚠️ **EXPOSE не публикует порт!**

```bash
docker run -p 3000:3000 myapp
```
</div>

<div>

## CMD

```dockerfile
# Exec form (рекомендуется)
CMD ["node", "server.js"]

# Shell form
CMD node server.js
```

## ENTRYPOINT vs CMD

```dockerfile
# ENTRYPOINT - основная команда
ENTRYPOINT ["node"]

# CMD - аргументы по умолчанию
CMD ["server.js"]

# Запуск: node server.js
```
</div>

</div>

---
layout: two-cols
---

# Node.js Dockerfile

```dockerfile
FROM node:18-alpine

LABEL maintainer="your@email.com"

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

ENV NODE_ENV=production \
    PORT=3000

EXPOSE 3000

USER node

CMD ["node", "server.js"]
```

::right::

## Сборка и запуск

```bash
docker build -t myapp:1.0 .

docker build -t myapp:latest .

docker run -d \
  -p 3000:3000 \
  --name myapp \
  myapp:1.0

curl http://localhost:3000
```

## Размер образа

```bash
docker images myapp

# REPOSITORY  TAG   SIZE
# myapp       1.0   170MB
```
---

# .dockerignore

```
# .dockerignore
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.env.*
*.md
.DS_Store
dist
coverage
.vscode
.idea
```

## Зачем нужен?

- ⚡ **Ускорение сборки** - меньше файлов в build context
- 🔒 **Безопасность** - не копируем секреты
- 📦 **Размер образа** - не включаем лишнее
---

# Multi-stage сборка

```dockerfile
# Stage 1: Builder
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Stage 2: Production
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
---

# Примеры

<div class="grid grid-cols-2 gap-4">

<div>

## React Frontend

```dockerfile
# Build
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
```

</div>

<div>

## .NET Backend

```dockerfile
# Build  
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app

# Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
```

</div>

</div>

---

# Production

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY public ./public
COPY src ./src
COPY tsconfig.json ./
RUN npm run build

FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chmod -R 755 /usr/share/nginx/html

EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
```

---

# Best Practices для Dockerfile

## 1. Используйте конкретные версии
```dockerfile
FROM node:18.17.0-alpine3.18  # ✅
FROM node:latest              # ❌
```

## 2. Минимизируйте количество слоев
```dockerfile
RUN apt-get update && apt-get install -y pkg1 pkg2  # ✅
RUN apt-get update                                  # ❌
RUN apt-get install -y pkg1                         # ❌
```

## 3. Не запускайте от root
```dockerfile
USER node  # для Node.js
USER nginx # для Nginx
```

## 4. Один процесс на контейнер
```dockerfile
CMD ["node", "server.js"]  # ✅ один процесс
CMD ["sh", "start.sh"]     # ❌ если start.sh запускает много процессов
```
---

# Проблемы при работе с множеством контейнеров

## Представьте приложение:

- Frontend (React)
- Backend (API)
- Database (PostgreSQL)
- Cache (Redis)
- Reverse Proxy (Nginx)

## Без Docker Compose:

```bash
docker run -d --network my-app --name db -e POSTGRES_PASSWORD=secret postgres
docker run -d --network my-app --name redis redis:alpine
docker run -d --network my-app --name api -p 5000:5000 myapi
docker run -d --network my-app --name frontend -p 3000:80 myfrontend
docker run -d --network my-app --name nginx -p 80:80 nginx
```
---

# Docker Compose

<div class="grid grid-cols-2 gap-4">

<div>

## Что это?

- Инструмент для контейнерных приложений
- Декларативная конфигурация в YAML
- Одна команда для всего стека
- Автоматическое управление сетями и volumes
## Команды

```bash
docker-compose up     # Запуск
docker-compose down   # Остановка
docker-compose ps     # Статус
docker-compose logs   # Логи
```
</div>

<div>

## docker-compose.yml

```yaml
version: '3.8'

services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
  
  api:
    build: ./api
    ports:
      - "5000:5000"
    depends_on:
      - db
  
  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - api
```
</div>

</div>

---

# Установка Docker Compose

## Docker Desktop (Windows/macOS)

✅ **Уже включен!**

```bash
docker compose version
```

## Linux

```bash
# Установка
sudo apt install docker-compose-plugin

# Проверка
docker compose version
```

## Старая vs новая команда

- `docker-compose` - старая (Python)
- `docker compose` - новая (Go, встроена в Docker CLI)
---

# Структура docker-compose.yml

```yaml
version: '3.8'  # Версия формата

services:       # Определение контейнеров
  service1:
    # конфигурация
  service2:
    # конфигурация

volumes:        # Named volumes (опционально)
  data:

networks:       # Пользовательские сети (опционально)
  frontend:
  backend:

configs:        # Конфигурационные файлы (опционально)

secrets:        # Секреты (опционально)
```

---

# Services - определение контейнеров

```yaml
services:
  web:
    # Использование готового образа
    image: nginx:alpine
    # Или сборка из Dockerfile
    build: ./frontend
    container_name: my-web-app
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      - NODE_ENV=production
      - API_URL=http://api:8080
```

**restart policies:**
- `no` - не перезапускать (default)
- `always` - всегда
- `on-failure` - при ошибке
- `unless-stopped` - пока не остановлен вручную
---

# Конфигурация сборки

<div class="grid grid-cols-2 gap-4">

<div>

## Простая сборка

```yaml
services:
  app:
    build: ./app
```

## Расширенная

```yaml
services:
  app:
    build:
      context: ./app
      dockerfile: Dockerfile.prod
      args:
        - NODE_ENV=production
        - VERSION=1.0.0
      target: production
```

</div>

<div>

## С image tag

```yaml
services:
  app:
    build: ./app
    image: myapp:1.0
```

## Multi-stage target

```yaml
services:
  app:
    build:
      context: .
      target: production
```

</div>

</div>

---

# Переменные окружения

<div class="grid grid-cols-2 gap-4">

<div>

## Inline

```yaml
services:
  app:
    environment:
      - NODE_ENV=production
      - DB_HOST=database
      - DB_PORT=5432
```

## Из файла

```yaml
services:
  app:
    env_file:
      - .env
      - .env.production
```

</div>

<div>

## Подстановка из хоста

```yaml
services:
  app:
    environment:
      - DB_PASSWORD=${DB_PASSWORD}
      - VERSION=${VERSION:-latest}
```

**.env файл:**
```bash
DB_PASSWORD=secret123
VERSION=1.0.0
```

</div>

</div>

⚠️ **Не коммитьте .env в Git!**

```bash
echo ".env" >> .gitignore
```
---

# Volumes в Compose

```yaml
services:
  web:
    volumes:
      - static_files:/var/www/html
      - /host/path:/container/path
      - ./src:/app/src
      - ./config:/app/config:ro

volumes:
  static_files:
    driver: local
    driver_opts:
      type: none
      device: /path/on/host
      o: bind
```

---

# Разработка с hot-reload

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "8080:8080"
    volumes:
      - ./frontend/src:/app/src
      - /app/node_modules
    environment:
      - REACT_APP_API_URL=http://localhost:8080
  
  backend:
    build: ./backend
    ports:
      - "5000:5000"
    volumes:
      - ./backend:/app
      - /app/node_modules
    command: npm run dev
    environment:
      - NODE_ENV=development
```

---

# Networks в Compose

```yaml
services:
  frontend:
    networks:
      - frontend
      - backend
  
  api:
    networks:
      - backend
      - database
  
  db:
    networks:
      - database

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
  database:
    driver: bridge
    internal: true  # Нет доступа наружу
```
---

# Depends_on - управление зависимостями

```yaml
services:
  web:
    depends_on:
      - db
      - redis
  db:
    image: postgres:15
  redis:
    image: redis:alpine
```

⚠️ **Ограничение:** `depends_on` не ждет готовности сервиса!

```yaml
  db:
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
  web:
    depends_on:
      db:
        condition: service_healthy
```
---

# Основные команды Docker Compose

```bash
# Запуск всех сервисов
docker compose up

# В фоновом режиме
docker compose up -d

# Пересборка образов
docker compose up --build

# Остановка и удаление
docker compose down

# С удалением volumes
docker compose down -v

# Статус сервисов
docker compose ps

# Логи всех сервисов
docker compose logs

# Логи конкретного сервиса
docker compose logs frontend
```

---

# Команды Compose

```bash
# Exec в сервис
docker compose exec backend bash

# Restart сервисов
docker compose restart

# Restart конкретного сервиса
docker compose restart backend

# Остановка без удаления
docker compose stop

# Запуск остановленных
docker compose start

# Пересборка образов
docker compose build

# Pull образов
docker compose pull

# Валидация конфигурации
docker compose config
```

---

# Override файлы - разные окружения

<div class="grid grid-cols-2 gap-4">

<div>

## docker-compose.yml (base)

```yaml
version: '3.8'
services:
  app:
    image: myapp:${VERSION}
    ports:
      - "${PORT}:80"
```

## docker-compose.override.yml (dev)

```yaml
services:
  app:
    build: .
    volumes:
      - ./src:/app/src
    environment:
      - DEBUG=true
```

**Автоматически!**
```bash
docker compose up
```
</div>

<div>

## docker-compose.prod.yml

```yaml
services:
  app:
    restart: always
    environment:
      - DEBUG=false
    deploy:
      resources:
        limits:
          memory: 512M
```

**Явно:**
```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  up -d
```
</div>

</div>

---

# Профили

```yaml
services:
  db:
    image: postgres:15
    # Всегда запускается
  
  api:
    build: ./api
    # Всегда запускается
  
  frontend:
    build: ./frontend
    # Всегда запускается
  
  adminer:
    image: adminer
    profiles: ["debug"]
    ports:
      - "8080:8080"
    # Только с --profile debug
  
  test-runner:
    build: ./tests
    profiles: ["testing"]
    # Только с --profile testing
```

```bash
# Обычный запуск (без debug инструментов)
docker compose up

# С debug tools
docker compose --profile debug up

# С тестами
docker compose --profile testing up
```
---

# Лучшие практики

## 1. Версионирование образов
```yaml
services:
  db:
    image: postgres:15.3-alpine  # ✅ конкретная версия
    # image: postgres:latest     # ❌ непредсказуемо
```

## 2. Использование .env файлов
```yaml
environment:
  - DB_PASSWORD=${DB_PASSWORD}   # ✅ из .env
  - DB_PASSWORD=secret123        # ❌ hardcode
```

## 3. Named volumes для данных
```yaml
volumes:
  - dbdata:/var/lib/postgresql/data   # ✅ named volume
  # - ./data:/var/lib/postgresql/data # ❌ bind mount для DB
```

## 4. Healthchecks для зависимостей
```yaml
depends_on:
  db:
    condition: service_healthy  # ✅ ждет готовности
  # depends_on: [db]            # ❌ только запуск
```

---

# Применение CI/CD к Docker проектам

## Pipeline для контейнеризованных приложений

**В лекции 1** узнали что такое CI/CD в общем виде.

Посмотрим как это применяется к проектам:

1. **Build** - сборка образов
2. **Test** - тестирование в контейнерах
3. **Push** - публикация
4. **Deploy** - запуск в целевом окружении

---

# Docker в GitHub Actions

```yaml {*}{maxHeight:'450px'}
name: Docker CI/CD

on:
  push:
    branches: [main]
jobs:
  docker:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      
      - name: Login to DockerHub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}
      
      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKER_USERNAME }}/myapp:latest
            ${{ secrets.DOCKER_USERNAME }}/myapp:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

# Docker Compose в CI

```yaml {*}{maxHeight:'450px'}
name: Integration Tests

on: [push, pull_request]

jobs:
  integration-test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Create .env file
        run: |
          echo "DB_PASSWORD=${{ secrets.DB_PASSWORD }}" >> .env
          echo "API_KEY=${{ secrets.API_KEY }}" >> .env
      
      - name: Start services
        run: docker compose up -d
      
      - name: Wait for services to be ready
        run: |
          timeout 60 bash -c 'until docker compose ps | grep healthy; do sleep 5; done'
      
      - name: Run integration tests
        run: docker compose exec -T backend npm run test:integration
      
      - name: Get logs
        if: failure()
        run: docker compose logs
      
      - name: Stop services
        if: always()
        run: docker compose down -v
```

---

# act - локальное тестирование GitHub Actions

## Что это?

Инструмент для запуска GitHub Actions **локально** на вашей машине

## Установка

```bash
# macOS
brew install act

# Windows (Chocolatey)
choco install act-cli

# Windows (Scoop)
scoop install act

# Linux
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```

## Проверка

```bash
act --version
```
---

# Использование act

```bash
# Список всех workflows и jobs
act --list

# Запуск всех workflows
act

# Эмуляция push event
act push

# Эмуляция pull_request
act pull_request

# Запуск конкретного job
act -j build

# Dry run (показать что будет выполнено)
act -n

# С передачей секретов
act -s DOCKER_PASSWORD=secret123

# Из файла с секретами
act --secret-file .secrets
```
---

# Использование act

```bash
# Использовать конкретный Docker образ
act -P ubuntu-latest=catthehacker/ubuntu:act-latest

# Verbose output
act -v

# Использовать конкретный workflow файл
act -W .github/workflows/ci.yml

# Эмуляция конкретной ветки
act push --ref refs/heads/develop

# Bind mount для volumes
act --bind
```

⚠️ **Ограничения act:**
- Не все функции GitHub Actions поддерживаются
- Self-hosted runners не эмулируются
- Некоторые actions могут работать иначе  
---

# Allure Reports

## Что это?

Фреймворк для создания **визуальных отчетов** о тестировании

## Возможности

- 📊 Графики и статистика
- 📝 Детализация каждого теста
- 📸 Скриншоты
- 📈 История прогонов
- 🏷️ Категоризация тестов

---

# Allure в GitHub Actions

```yaml {*}{maxHeight:'450px'}
name: Tests with Allure

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests with Allure
        run: npm test  # генерирует allure-results/
      
      - name: Get Allure history
        uses: actions/checkout@v3
        if: always()
        continue-on-error: true
        with:
          ref: gh-pages
          path: gh-pages
      
      - name: Allure Report action
        uses: simple-elf/allure-report-action@master
        if: always()
        with:
          allure_results: allure-results
          allure_history: allure-history
          keep_reports: 20
```

---

# Включение GitHub Pages

## Настройка репозитория

1. Перейти в **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **gh-pages** (корень или `/docs`)
4. Save

## После первого деплоя

Ваш Allure Report будет доступен по адресу:

```
https://<username>.github.io/<repo>/reports/<run_number>
```

---

# Лабораторная №1

## Что будем делать?

Full-stack приложение с CI/CD:

- **Frontend:** React + TypeScript в Nginx
- **Backend:** .NET 8 Web API
- **База данных:** PostgreSQL
- **Контейнеризация:** Docker + Docker Compose
- **CI/CD:** GitHub Actions
- **Тестирование:** Модульные и контрактные тесты
- **Отчеты:** Allure Reports на GitHub Pages

---

# Создание GitHub аккаунта

## Если еще нет аккаунта

1. Перейти на [github.com](https://github.com)
2. Click **Sign up**
3. Ввести email, password, username
4. Пройти верификацию
5. Подтвердить email
5. Настроить 2FA

## Создание Personal Access Token (PAT)

Для работы с GitHub API и packages:

1. Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate new token
3. Выбрать scopes: `repo`, `workflow`, `write:packages`
4. Забрать токен
---

# Установка Git

<div class="grid grid-cols-3 gap-4">

<div>

## Windows

```bash
# Скачать installer
# https://git-scm.com/download/win

# Или через Chocolatey
choco install git

# Или через winget
winget install Git.Git
```

**Проверка:**
```bash
git --version
```

</div>

<div>

## macOS

```bash
# Через Homebrew
brew install git

# Или Xcode Command Line Tools
xcode-select --install
```

**Проверка:**
```bash
git --version
```

</div>

<div>

## Linux

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install git

# Fedora
sudo dnf install git

# Arch
sudo pacman -S git
```

**Проверка:**
```bash
git --version
```

</div>

</div>

---

# Настройка Git

```bash
# Глобальные настройки пользователя
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
# Проверка настроек
git config --list
```

## SSH ключ

```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
cat ~/.ssh/id_ed25519.pub
# Добавить в GitHub: Settings → SSH and GPG keys → New SSH key
```
---

# Установка Node.js и npm

<div class="grid grid-cols-3 gap-4">

<div>

## Windows

```bash
# Скачать installer
# https://nodejs.org

# Или через Chocolatey
choco install nodejs-lts

# Или через winget
winget install OpenJS.NodeJS.LTS
```

</div>

<div>

## macOS

```bash
# Через Homebrew
brew install node@22

# Или через nvm (рекомендуется)
brew install nvm
nvm install 22
nvm use 22
```

</div>

<div>

## Linux

```bash
# Ubuntu/Debian (NodeSource)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Или через nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 22
```

</div>

</div>

## Проверка

```bash
node --version
npm --version

# Глобальные пакеты
npm install -g pnpm  # опционально, альтернатива npm
```
---

# Установка .NET SDK

<div class="grid grid-cols-3 gap-4">

<div>

## Windows

```bash
# Через winget
winget install Microsoft.DotNet.SDK.8

# Или скачать installer
# https://dotnet.microsoft.com/download
```

</div>

<div>

## macOS

```bash
# Через Homebrew
brew install --cask dotnet-sdk

# Или скачать .pkg
# https://dotnet.microsoft.com/download
```

</div>

<div>

## Linux

```bash
# Ubuntu 22.04
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt update
sudo apt install -y dotnet-sdk-8.0
```

</div>

</div>

## Проверка

```bash
dotnet --version
```
---

# IDE и расширения

## **Visual Studio Code** 

```bash
code --install-extension ms-azuretools.vscode-docker
code --install-extension github.vscode-github-actions
code --install-extension ms-dotnettools.csdevkit
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
```

**Или через GUI:**
- Docker
- GitHub Actions
- C# Dev Kit
- ESLint
- Prettier
- GitLens
