**Язык:** Русский | [English](README.en.md)

# Transmute Frontend

Frontend сервиса конвертации файлов Transmute на React + TypeScript + Vite + Tailwind CSS.

## Разработка

Используйте Node.js 26, чтобы соответствовать CI и сборке Docker. Плагин Vite для Tailwind CSS 4
читает определения темы и пути к исходникам из `src/index.css`.

Установка зависимостей:
```bash
npm install
```

Запуск сервера разработки:
```bash
npm run dev
```

## Сборка

Сборка для продакшена:
```bash
npm run build
```

Будут созданы статические файлы в каталоге `dist/`, которые может раздавать FastAPI.

## Предпросмотр продакшен-сборки

```bash
npm run preview
```

## Линтинг

```bash
npm run lint
```