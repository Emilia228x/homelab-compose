# homelab-compose

Self-hosted стек на Podman (rootless) + podman-compose.

## Сервисы

| Сервис | Назначение |
|---|---|
| drasl | Auth-сервер Minecraft |
| flood | Web-UI для rTorrent |
| hermes_agent | Агент с dashboard |
| i2pd | I2P-роутер |
| kilo_code | Web-IDE / агент |
| librechat | LLM-чат (SearXNG как поиск) |
| llama.cpp | Инференс GGUF |
| sillyTavern | Фронтенд для LLM |
| startLux-decision | — |
| syncthing | Синхронизация файлов |
| tor | SOCKS5-прокси |

## Запуск

```bash
cp .env.example .env   # заполнить секреты
podman-compose up -d
