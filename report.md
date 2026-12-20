Я нарешал на 6
initialize: curl.exe -i -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" --data "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-11-25\",\"capabilities\":{},\"clientInfo\":{\"name\":\"gchern\",\"version\":\"1.0\"}}}" http://127.0.0.1:8000/mcp, выдало HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:27:10 GMT
server: uvicorn
content-type: application/json
content-length: 275
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}

notifications/initialized: curl.exe -i -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data "{\"jsonrpc\":\"2.0\",\"method\":\"notifications/initialized\"}" http://127.0.0.1:8000/mcp выдало HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 13:53:34 GMT
server: uvicorn
content-type: application/json
content-length: 0

tools/list: curl.exe -i -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/list\",\"params\":{}}" http://127.0.0.1:8000/mcp выдало
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:59:03 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}

tools/call: curl.exe -i -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data "{\"jsonrpc\":\"2.0\",\"id\":3,\"method\":\"tools/call\",\"params\":{\"name\":\"ping\",\"arguments\":{}}}" http://127.0.0.1:8000/mcp выдало
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:01:10 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
На что я посмотрел в inputSchema, чтобы выбрать аргументы: в аргументах выбрал пусто т.к в схеме в properties пусто, тип просто объект и нет required

выводы тестов: test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK

Список инструментов после регистрации поиска: {"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

Мои вызовы для orbit и ORBIT и оба результата: для orbit curl.exe -i -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data "{\"jsonrpc\":\"2.0\",\"id\":67,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"orbit\"}}}" http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:54:43 GMT
server: uvicorn
content-type: application/json
content-length: 136

{"jsonrpc":"2.0","id":67,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}

для ORBIT curl.exe -i -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -H "MCP-Protocol-Version: 2025-11-25" --data "{\"jsonrpc\":\"2.0\",\"id\":67,\"method\":\"tools/call\",\"params\":{\"name\":\"lookup_club_room\",\"arguments\":{\"club_id\":\"ORBIT\"}}}" http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 14:56:03 GMT
server: uvicorn
content-type: application/json
content-length: 176

{"jsonrpc":"2.0","id":67,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}