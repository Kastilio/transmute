**Язык:** Русский | [English](README.en.md)

<h1>
  <picture height=23px>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/brand/beaker-white.svg" height=23px />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/brand/beaker-black.svg" height=23px />
    <img alt="Логотип Transmute, небольшая колба" src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/brand/beaker-white.svg" height=23px />
  </picture>
  Transmute
</h1>

[![License](https://img.shields.io/badge/license-MIT-green?logo=git&logoColor=white)](https://github.com/Kastilio/transmute/blob/main/LICENSE)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://github.com/Kastilio/transmute/blob/main/docker-compose.yml)

![GitHub repo size](https://img.shields.io/github/repo-size/Kastilio/transmute?logo=github&logoColor=white&color=gray&cacheSeconds=14400)

**Transmute** — бесплатный инструмент с открытым исходным кодом для конвертации и сжатия файлов с автономным размещением (self-hosted), созданный для приватности и автоматизации. Конвертируйте изображения, видео, аудио, документы, таблицы, субтитры и шрифты полностью локально или сжимайте поддерживаемые файлы, не передавая ничего третьим лицам. Развёртывается за считанные секунды с помощью Docker, без ограничений на размер файлов, без водяных знаков и без внешнего доступа к вашим файлам.

## Скриншоты
| Рабочая область | Загруженные файлы | Ранее конвертированные | Настройки |
| --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/workspace.png" width=100%> | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/files.png" width=100%> | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/jobs.png" width=100%> | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/settings.png" width=100%> |

Хотите поддержать проект или следить за ним? Поставьте звёздочку или участвуйте в развитии!

## Возможности

- **Приватность прежде всего**: файлы обрабатываются на вашем собственном сервере и никогда не передаются третьим лицам
- **OIDC / SSO** работает с такими провайдерами, как Authentik.
- **Большие файлы** загружаются без ограничений на размер со стороны приложения. Обработка зависит от доступной памяти и места на диске.
- **Поддержка 100+ форматов**: изображения, видео, аудио, документы, таблицы, субтитры и шрифты
- **Встроенная аутентификация**: учётные записи пользователей, ролевой доступ и поддержка API-ключей из коробки
- **Готовность к Docker**: развёртывание одной командой, сложная настройка не требуется
- **REST API**: автоматизируйте и встраивайте конвертацию файлов через встроенный API с документацией OpenAPI
- **Несколько тем**: восемь встроенных тем с опциональным автоматическим переключением светлого и тёмного режимов

> [!WARNING]
> **Внимательно подумайте, прежде чем выставлять Transmute в открытый интернет / WAN.**
> Transmute включает встроенную аутентификацию и изоляцию данных по пользователям, но рассчитан на доверенные сети. Если вы выводите его за пределы ЛВС, поместите его за обратным прокси-сервером с TLS и ограничением частоты запросов. Мейнтейнеры не несут ответственности за проблемы безопасности, возникающие из-за вашей конфигурации развёртывания.

## Быстрый старт
```bash
wget "https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/docker-compose.yml" && docker compose up -d
```
Затем откройте [localhost:3313](http://localhost:3313)

## Что заменяет Transmute?
*Замечу: я люблю все эти сервисы и часто ими пользуюсь. Transmute пока не дотягивает ни до одного из них. Но он дотянется!*
| Сервис | Без ограничений размера | Приватный | Бесплатный API |
| ------- | -------------- | ------- | -------- |
| [CloudConvert.com](https://cloudconvert.com/) | ❌ | ❌ | ❌ |
| [FreeConvert.com](https://www.freeconvert.com/) | ❌ | ❌ | ❌ |
| [Convertio.co](https://convertio.co/) | ❌ | ❌ | ❌ |
| [Vert.sh](https://vert.sh/) | ✅ | ✅ | ❌ |
| [ConvertX](https://github.com/C4illin/ConvertX) | ✅ | ✅ | ❌ |
| **Transmute** | ✅ | ✅ | ✅ |

## Поддерживаемые форматы

Полный список поддерживаемых форматов и пар конвертаций доступен в документации API приложения (см. раздел «Документация API» ниже).

## Темы

| Тёмная тема      | Скриншот | Светлая тема     | Скриншот |
| ---------------- | ---------- | ---------------- | ---------- |
| Rubedo (по умолчанию) | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/rubedo.png" width=100%> | Albedo           | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/albedo.png" width=100%> |
| Citrinitas       | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/citrinitas.png" width=100%> | Aurora           | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/aurora.png" width=100%> |
| Viriditas        | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/viriditas.png" width=100%> | Caelum           | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/caelum.png" width=100%> |
| Nigredo          | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/nigredo.png" width=100%> | Argentum | <img src="https://raw.githubusercontent.com/Kastilio/transmute/refs/heads/main/assets/screenshots/argentum.png" width=100%> |

## Документация API
Когда приложение запущено, документация API доступна по адресу http://TRANSMUTE_IP:3313/api/docs

## Участие в развитии

Transmute развивается людьми, а изменения ревьюит мейнтейнер. Смотрите [руководство по участию](https://github.com/Kastilio/transmute?tab=contributing-ov-file), чтобы узнать, как присоединиться.

### Наши awesome-контрибьюторы

<a href="https://github.com/Kastilio/transmute/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Kastilio/transmute" alt="Изображение со всеми контрибьюторами"/>
</a>