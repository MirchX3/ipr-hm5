# Отчет по ДЗ 5

Я нарешал на **<Вставьте число>**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ
```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-d '{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": {},
    "clientInfo": {
      "name": "nikita",
      "version": "1.0"
    }
  }
}'
```

Ответ сервера:

```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:14:13 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
Сервер вернул ту же версию протокола, которую я указал в запросе (2025-11-25)
- `notifications/initialized`: моя команда и HTTP-статус
```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
```

ответ сервера:

```text
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 14:25:42 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

сервер принял уведомление и вернул статус 202 без тела ответа
- `tools/list`: моя команда и ответ
```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}'
```

ответ сервера:

```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:26:52 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`: моя команда и ответ
```bash
curl -i http://127.0.0.1:8000/mcp \
-H "Content-Type: application/json" \
-H "Accept: application/json, text/event-stream" \
-H "MCP-Protocol-Version: 2025-11-25" \
-d '{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```

ответ сервера:

```text
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:43:30 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
посмотрел на поле properties в inputSchema и оно оказалось пустым, поэтому я понял что функция не требует аргументов и передал пустой объект {}

## 6. Поиск аудитории на localhost

- Вывод тестов:
- Список инструментов после регистрации поиска:
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
