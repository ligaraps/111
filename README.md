# Karing Proxy Configuration

Конфигурация прокси-серверов для приложения [Karing](https://karing.pro/).

## 📁 Файлы конфигурации

| Файл | Формат | Описание |
|------|--------|----------|
| `karing-config.yaml` | Clash YAML | Основная конфигурация (рекомендуется) |
| `karing-config-singbox.json` | sing-box JSON | Альтернативная конфигурация |

## 🚀 Быстрый старт

### Способ 1: Импорт через URL (подписка)

1. Разместите файл конфигурации на веб-сервере или GitHub Gist
2. В Karing нажмите **+** → вставьте URL
3. Конфигурация будет автоматически загружена и импортирована

### Способ 2: Импорт локального файла

1. Скопируйте файл `.yaml` или `.json` на устройство
2. В Karing нажмите **+** → **File** → выберите файл
3. Конфигурация будет импортирована

## 🔧 Настройка серверов

### Перед использованием замените:

- `server` — IP-адрес или домен вашего сервера
- `port` — порт сервера
- `password` / `uuid` — ваши учётные данные
- `public-key` / `short-id` — ключи для Reality

## 📋 Поддерживаемые протоколы

| Протокол | Файл YAML | Файл JSON | Примеры серверов |
|----------|:---------:|:---------:|-----------------|
| Shadowsocks | ✅ | ✅ | US, JP, HK |
| VLESS (Reality) | ✅ | ✅ | US |
| VLESS (WebSocket) | ✅ | ✅ | DE |
| VLESS (gRPC) | ✅ | — | NL |
| VMess (WebSocket) | ✅ | ✅ | SG |
| VMess (HTTP) | ✅ | — | US |
| Trojan | ✅ | ✅ | JP, HK |
| Hysteria2 | ✅ | ✅ | US |
| TUIC | ✅ | ✅ | SG |

## 🌐 Группы прокси

| Группа | Тип | Назначение |
|--------|-----|-----------|
| 🚀 Auto Select | url-test | Автоматический выбор (наименьшая задержка) |
| 🔯 Manual Select | select | Ручной выбор сервера |
| ♻️ Fallback | fallback | Автопереключение при сбое |
| 🇺🇸 US Servers | url-test | Серверы США |
| 🇯🇵 JP Servers | url-test | Серверы Японии |
| 🇭🇰 HK Servers | url-test | Серверы Гонконга |
| 🇸🇬 SG Servers | url-test | Серверы Сингапура |
| 📲 Telegram | select | Маршрутизация Telegram |
| ▶️ YouTube | select | Маршрутизация YouTube |
| 🔍 Google | select | Маршрутизация Google |
| 🎬 Streaming | select | Netflix, Disney+, HBO, TikTok |
| 🤖 AI Services | select | ChatGPT, Claude, Gemini |
| 🛑 AdBlock | select | Блокировка рекламы |
| 🐟 Final | select | Правило по умолчанию |

## 📱 Совместимость

- **Karing** (iOS / Android / Windows / macOS / tvOS)
- **Clash Meta (mihomo)**
- **Clash Verge Rev**
- **FlClash**
- Любое приложение с поддержкой Clash YAML или sing-box JSON

## ⚙️ Основные параметры

```yaml
mixed-port: 10801       # Прокси-порт
mode: rule              # Режим правил
enhanced-mode: fake-ip  # DNS режим
allow-lan: true         # LAN доступ
ipv6: true              # Поддержка IPv6
```

## 🔒 DNS

Используются зашифрованные DNS:
- **Прямые (CN):** DoH `doh.pub`, `dns.alidns.com`
- **Прокси:** DoH `1.1.1.1`, `dns.google`
- **Fallback:** DoT `8.8.4.4:853`

## 📝 Лицензия

MIT
