# Nulio: подключение ИИ к базам 1С

Nulio отвечает на вопросы ИИ о данных ваших баз 1С:Предприятие с правами вашего пользователя 1С. Адрес сервера MCP: `https://nulio.ru/mcp` (Streamable HTTP, вход через OAuth 2.1 на nulio.ru).

В этом репозитории только файлы подключения для разных ИИ-клиентов: Cursor, Claude Code, Gemini CLI, Kiro, Cline, DeepSeek Harness, Antigravity и LM Studio. Исходного кода сервиса здесь нет: сервис работает на [nulio.ru](https://nulio.ru).

## Что нужно заранее

- Организация в кабинете [nulio.ru](https://nulio.ru): администратор подключил компьютер с 1С и базы ([инструкция](https://nulio.ru/docs/start/)).
- Вы приняли приглашение и вошли в базу 1С под своим именем ([как подключить свой ИИ](https://nulio.ru/docs/connect-ai/)).
- В разделе «Подключения ИИ» выбран «Другой ИИ». Если администратор ограничил список ИИ, «Другой ИИ» должен быть в нём разрешён.

При первом обращении клиент откроет nulio.ru: войдите и нажмите «Разрешить». Пароль от 1С клиент ИИ не видит. Ссылка на вход всегда ведёт на nulio.ru; если адрес другой, пароль не вводите.

ИИ видит и делает в 1С только то, что разрешено вашему пользователю 1С. Изменения в базе идут через предпросмотр и подтверждение.

## Проверено вживую

Подключение проверено в ChatGPT и Claude. Клиенты ниже используют те же адрес и вход; мы проверяем их по очереди. Если что-то не работает, напишите в [поддержку](https://nulio.ru/support/).

## Cursor

Установите плагин из каталога или добавьте в `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nulio": { "url": "https://nulio.ru/mcp" }
  }
}
```

## Claude Code

```sh
claude mcp add --transport http nulio https://nulio.ru/mcp
```

Или как плагин из этого репозитория:

```sh
/plugin marketplace add netbka/nulio-plugins
/plugin install nulio@nulio
```

## Gemini CLI

```sh
gemini extensions install https://github.com/netbka/nulio-plugins
```

## Kiro

В Kiro откройте панель Powers, выберите **Add Custom Power** → **Import power from GitHub** и укажите `https://github.com/netbka/nulio-plugins/tree/main/kiro-power`.

## Cline и другие клиенты с файлом настроек MCP

```json
{
  "mcpServers": {
    "nulio": { "type": "streamableHttp", "url": "https://nulio.ru/mcp" }
  }
}
```

Пошаговая установка для агента: [llms-install.md](llms-install.md).

## DeepSeek Harness

Клиент MCP в DeepSeek Harness передаёт только постоянные заголовки, поэтому пакет запускает [`mcp-remote`](https://github.com/geelen/mcp-remote): он открывает nulio.ru для входа и сам обновляет токен. Нужен Node.js 22.19 или новее.

Скачайте `nulio-dsh-1.0.0.tgz` из [последнего выпуска](https://github.com/netbka/nulio-plugins/releases/latest) и выполните:

```sh
dsh plugin --profile web add ./nulio-dsh-1.0.0.tgz
dsh web
```

Удалить: `dsh plugin --profile web remove nulio-dsh`.

## Antigravity

```sh
agy plugin install https://github.com/netbka/nulio-plugins
```

Плагин запускает `mcp-remote` так же, как пакет DeepSeek Harness.

## Devin

Папка `devin/` — плагин для каталога Devin: сервер `https://nulio.ru/mcp`, вход через браузер.

## LM Studio

Добавьте в `mcp.json` LM Studio (Program → Install → Edit mcp.json):

```json
{
  "mcpServers": {
    "nulio": {
      "command": "npx",
      "args": ["-y", "mcp-remote@0.15.1", "https://nulio.ru/mcp"]
    }
  }
}
```

## Ссылки

- Сайт: https://nulio.ru
- Документация: https://nulio.ru/docs/
- Безопасность: https://nulio.ru/bezopasnost/
- Политика конфиденциальности: https://nulio.ru/policy/
- Поддержка: https://nulio.ru/support/

Файлы этого репозитория распространяются по лицензии MIT. Сервис Nulio работает по [оферте](https://nulio.ru/oferta/).
