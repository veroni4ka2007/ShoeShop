# Установка и запуск ShoeStore

Готовое Windows-приложение ShoeStore поставляется в виде onedir-сборки.
База данных PostgreSQL **не упакована** внутрь EXE: она запускается отдельно
через Docker Compose. Для работы приложения необходимы Docker Desktop и
подготовленная база.

## Требования

- Windows 10/11;
- Docker Desktop с Linux containers и Docker Compose v2;
- свободный порт хоста 5433 (или другой, если задан в `.env`);
- права на запуск исполняемых файлов из каталога поставки.

## Состав комплекта

- `application/ShoeStore/` — полная onedir-сборка: `ShoeStore.exe` и каталог `_internal`;
- `deployment/compose.yaml` — конфигурация PostgreSQL и сервиса db-check;
- `deployment/.env.example` — образец переменных окружения;
- `deployment/database/shoe_store.sql` — скрипт создания таблиц и учебных данных;
- `config.ini.example` — образец настроек подключения без пароля;
- `README.md` — описание проекта;
- `INSTALL.md` — данная инструкция.

EXE нельзя переносить отдельно от `_internal`: в режиме onedir все зависимости
должны оставаться рядом с исполняемым файлом.

## Подготовка базы данных

1. Распакуйте архив в удобный каталог, например `C:\ShoeStore-release`.
2. Скопируйте `deployment/.env.example` в `deployment/.env`.
3. Задайте в `.env` собственный локальный пароль в `POSTGRES_PASSWORD`.
  <FILE>.env не должен попадать в Git и в архив для преподавателя.
4. Из каталога `deployment` выполните:
   ```powershell
   docker compose up -d
   docker compose ps
   ```
5. Если база новая (пустая), импортируйте SQL-скрипт:
   ```powershell
   docker compose cp database/shoe_store.sql db:/tmp/shoe_store.sql
   docker compose exec db psql -v ON_ERROR_STOP=1 -U shoe_user -d shoe_store -f /tmp/shoe_store.sql
   docker compose run --rm db-check
   ```
   Для уже заполненной базы повторный импорт без проверки недопустим:
   возможна ошибка `relation already exists`.

## Настройка приложения

Скопируйте `config.ini.example` в `config.ini` и положите его **в ту же папку,
где находится `ShoeStore.exe`**, именно оттуда сборка читает внешнюю
конфигурацию. Укажите параметры подключения к контейнерной базе:

```ini
[database]
host = localhost
port = 5433
name = shoe_store
user = shoe_user
password = ВАШ_ЛОКАЛЬНЫЙ_ПАРОЛЬ
```

Имя секции и ключи должны соответствовать формату вашего проекта.
Реальный пароль не включается в архив и не показывается на снимках экрана.

## Запуск

Запустите `application/ShoeStore/ShoeStore.exe` двойным щелчком либо из
PowerShell:

```powershell
& "C:\ShoeStore-release\application\ShoeStore\ShoeStore.exe"
```

В окне входа можно нажать «Войти как гость» для просмотра каталога.

## Проверка

- окно открывается, каталог загружается;
- изображения товаров отображаются (ресурсы включены в сборку);
- значения цен и остатков совпадают с данными в PostgreSQL;
- при остановке базы (`docker compose stop db`) приложение показывает
  сообщение «Ошибка БД» и подсказку проверить `config.ini`;
- после `docker compose start db` подключение работает снова.

Безопасная проверка соединения (без показа пароля):

```powershell
docker compose run --rm db-check
```

## Остановка

```powershell
docker compose stop
```

Не используйте `docker compose down -v` без резервной копии: команда удаляет
именованный том `db_data` и приведёт к потере данных.

## Типичные проблемы

| Симптом | Действие |
|---|---|
| EXE не запускается | переносить нужно всю папку `ShoeStore`, а не только EXE |
| Нет изображений | проверить, что со сборкой скопирован `_internal` |
| config.ini не найден | файл должен лежать рядом с `ShoeStore.exe` |
| Нет подключения к БД | `docker compose ps`, сверить `localhost:5433` и пароль |
| База пустая | выполнить импорт SQL по разделу «Подготовка базы данных» |
