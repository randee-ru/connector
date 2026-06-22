# Randee Connector (`randee.connector`)

Это **Bitrix-модуль**, а не компонент.

Он дает:

- админ-настройки в Bitrix;
- стабильный JSON endpoint для Randee Builder;
- доступ к данным `iblock` через `api_key`;
- поддержку CORS для Builder-подключений.

Текущая версия: `0.3.1`

## Структура

```text
package.json
payload/
  local/
    modules/
      randee.connector/
        admin/
          menu.php
        install/
          index.php
          version.php
        options.php
        include.php
        tools/
          connector.php
```

## Что делает модуль

Endpoint:

`/local/modules/randee.connector/tools/connector.php`

Поддерживаемые действия:

- `ping`
- `iblocks.list`
- `iblock.schema`
- `elements.list`
- `element.get`

Авторизация:

- обязательный `api_key`
- настраивается в админке модуля

## Где настраивается

Админка Bitrix:

`/bitrix/admin/settings.php?mid=randee.connector&lang=ru`

Там задаются:

- `api_key`
- `allowed_origins`
- `allowed_iblock_ids`
- `default_page_size`
- `max_page_size`

## Установка

### Через Marketplace

1. Сформировать ZIP с корнем:
   - `package.json`
   - `payload/`
2. Загрузить пакет в ваш update/marketplace pipeline.
3. Установить модуль на сайт.

### Вручную

1. Скопировать `payload/local/modules/randee.connector/` в:
   - `/local/modules/randee.connector/`
2. Открыть админку Bitrix.
3. Установить модуль `randee.connector`.
4. Задать `api_key` и при необходимости ограничения по инфоблокам.

## Пример запроса

```text
/local/modules/randee.connector/tools/connector.php?action=ping&api_key=SECRET
```

```text
/local/modules/randee.connector/tools/connector.php?action=iblocks.list&api_key=SECRET
```

## Сборка ZIP

Из корня этого репозитория:

```bash
zip -r randee-connector-module-v0.3.1.zip package.json payload
```

Важно: `package.json` должен лежать в корне архива.

## Примечание

Этот репозиторий собран из модульной версии `randee.connector` и предназначен для чтения, установки и обновления через marketplace-пайплайн.
