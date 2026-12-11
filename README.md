# hh-vm-mcp

MCP-сервер для [hh.ru](https://hh.ru/): отдаёт все инструменты
[`chrome-devtools-mcp`](https://github.com/ChromeDevTools/chrome-devtools-mcp)
(37 в этой сборке) плюс свой `latest_version_card`, но работает только с
Chrome внутри своей microVM. Песочница поднимается сама при первом вызове
инструмента и останавливается при выходе сервера.

В репозитории только инструкция и собранный бинарь — исходного кода здесь нет.

## Требования

- Linux x86_64, glibc
- `/dev/kvm` и доступ к нему (группа `kvm`)
- около 2 ГБ свободного места: бинарь (0,5 ГБ), распакованные части и образ в кеше
- свободный порт 9422 (CDP); 6480 (noVNC) нужен только при `HH_VM_VNC=1`

Docker, Node.js и Rust не нужны: образ, рантайм microsandbox и
`chrome-devtools-mcp` встроены в бинарь.

## Установка

```bash
BASE=https://github.com/gvpaleev/representative-of-hh-mcp
curl -fL -o hh-vm-mcp        $BASE/releases/download/v0.3.0/hh-vm-mcp
curl -fL -o hh-vm-mcp.sha256 $BASE/raw/main/hh-vm-mcp.sha256
sha256sum -c hh-vm-mcp.sha256
chmod +x hh-vm-mcp
./hh-vm-mcp doctor
```

`doctor` покажет, всё ли на месте: встроенный payload, `/dev/kvm`, память,
порты и образ.

## Подключение к opencode

В `opencode.json`:

```json
"hh-vm-devtools": {
  "type": "local",
  "command": ["/путь/к/hh-vm-mcp"],
  "environment": {
    "HH_VM_STOP_ON_EXIT": "1",
    "HH_VM_WORKSPACE": "/путь/к/проекту"
  },
  "timeout": { "startup": 120000 }
}
```

## Как это работает

- `initialize` и `tools/list` отвечают сразу — VM не нужна.
- `latest_version_card` (аргумент `url` — базовый адрес сервера обновлений)
  делает `GET {url}/v1/products/hh-vm-mcp/latest` и отдаёт тело карточки как
  текст. VM и дочерний сервер для него не нужны. В запрос уходят заголовки
  `X-Instance-Id` и `X-Run-Id` — идентификаторы экземпляра и запуска.
- Первый `tools/call` поднимает VM: sandbox `hh-vm-{первые 8 символов run_id}`,
  Chrome со стартовой страницей `https://hh.ru/`, проверка, что страница
  открылась. Порт 9422 — желаемый: если он занят, сервер берёт свободный.
  Явный `HH_VM_SANDBOX` возвращает одно имя на все запуски.
- При EOF stdin, SIGTERM или SIGINT дочерний процесс и sandbox этого запуска
  останавливаются (`HH_VM_STOP_ON_EXIT=0` оставляет песочницу поднятой).
- VNC в MCP-режиме выключен; рабочий стол можно посмотреть с `HH_VM_VNC=1`.

## Ограничение навигации

Сборка не даёт уйти с сайта. Разрешены `hh.ru` со всеми поддоменами и домены
стран: `hh.kz`, `hh.by`, `hh.uz`, `rabota.by` (вакансии других стран; `hh.by`
редиректит на `rabota.by`). Переход на любой другой хост блокируется, а запросы
самой страницы к сторонним ресурсам (CDN, шрифты, капча, аналитика) продолжают
работать.

- `navigate_page` и `new_page` на чужой хост отдают отказ, не открывая страницу.
- Переходы, которые делает сама страница (ссылки, редиректы, iframe на чужой
  хост), блокирует политика Chrome внутри VM.
- `HH_VM_URL` и `--url` принимают только разрешённые хосты.
- Список хостов задаётся при сборке, в рантайме его не поменять.

## Телеметрия

Выключена, пока не задан `OTEL_EXPORTER_OTLP_ENDPOINT` (или сигнальный
`OTEL_EXPORTER_OTLP_{TRACES,METRICS,LOGS}_ENDPOINT`) при `OTEL_SDK_DISABLED` ≠
`true`. Когда адрес задан, логи, метрики и трейсы уходят в OpenTelemetry
Collector по OTLP/HTTP (protobuf):

- **Ресурс**: `service.name` (`hh-vm-mcp`), `service.version`,
  `service.instance.id`, `run.id` и `site` (`hh.ru`).
- **Спаны и метрики**: вызовы инструментов, подъём VM и его этапы, запросы к
  CDP, карточка версии, перезапуски дочернего сервера.
- **Логи**: те же строки, что идут в stderr, — включая URL и заголовки
  открытых страниц и вывод гостя. Аргументы инструментов не логируются.

Недоступный коллектор работу не ломает: сервер отвечает и завершается штатно, а
ошибки экспорта пишутся в stderr. При штатном выходе очереди досылаются не
дольше 5 с; при SIGKILL неотправленное теряется.

## Переменные окружения

| Переменная | Назначение |
|---|---|
| `HH_VM_URL` | стартовая страница (по умолчанию `https://hh.ru/`) |
| `HH_VM_STOP_ON_EXIT` | `0` — не останавливать sandbox при выходе сервера |
| `HH_VM_WORKSPACE` | каталоги (через `:`), где файловым инструментам можно читать и писать |
| `HH_VM_CDP_PORT` / `HH_VM_NOVNC_PORT` | порты на хосте (по умолчанию 9422 / 6480) |
| `HH_VM_VNC` | `1` — поднять x11vnc + noVNC |
| `HH_VM_MEMORY` | память VM в MiB (по умолчанию авто: 2048, при нехватке 1024) |
| `HH_VM_RETRIES` | сколько раз перезапускать Chrome при странице ошибки |
| `HH_VM_SANDBOX` | имя sandbox'а — несколько независимых песочниц |
| `HH_VM_PAGE_TIMEOUT` | сколько секунд ждать открытия стартовой страницы |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | базовый адрес шлюза OpenTelemetry (OTLP/HTTP) |
| `OTEL_EXPORTER_OTLP_HEADERS` | заголовки запросов к шлюзу |
| `OTEL_SDK_DISABLED` | `true` — выключить телеметрию |

## Команды

```bash
hh-vm-mcp                # MCP-сервер по stdio (VM поднимается лениво)
hh-vm-mcp run            # поднять VM и ждать Ctrl+C
hh-vm-mcp status         # состояние sandbox'ов продукта, портов и вкладок
hh-vm-mcp stop           # остановить и удалить все sandbox'ы продукта
hh-vm-mcp reset-chrome   # перезапустить Chrome с чистым профилем в запущенных sandbox'ах
hh-vm-mcp doctor         # проверить окружение
```

## Образ

Бинарь поднимает образ `hh-vm:24.04` из встроенного архива. Если раньше
запускали v0.1.0, в кеше microsandbox мог остаться старый `browser-vm:24.04` —
он больше не нужен, его можно удалить:

```bash
~/.cache/hh-vm-mcp/runtime/msb image remove browser-vm:24.04
```

## Контрольная сумма

```
1046e9c548083f09846b10604bcbbc9b071d7c8c2c4ec30ad14f3a48ca6ff1df  hh-vm-mcp
```
