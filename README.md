# hh-vm-mcp

MCP-сервер для [hh.ru](https://hh.ru/): отдаёт все инструменты
[`chrome-devtools-mcp`](https://github.com/ChromeDevTools/chrome-devtools-mcp)
(33 в этой сборке), но работает только с Chrome внутри своей microVM.
Песочница поднимается сама при первом вызове инструмента и останавливается
при выходе сервера.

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
curl -fL -o hh-vm-mcp        $BASE/releases/download/v0.2.0/hh-vm-mcp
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
- Первый `tools/call` поднимает VM: sandbox `hh-vm`, Chrome со стартовой
  страницей `https://hh.ru/`, проверка, что страница открылась.
- При EOF stdin, SIGTERM или SIGINT дочерний процесс и sandbox останавливаются
  (`HH_VM_STOP_ON_EXIT=0` оставляет песочницу поднятой).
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

## Команды

```bash
hh-vm-mcp                # MCP-сервер по stdio (VM поднимается лениво)
hh-vm-mcp run            # поднять VM и ждать Ctrl+C
hh-vm-mcp status         # состояние sandbox'а, портов и вкладки
hh-vm-mcp stop           # остановить и удалить sandbox
hh-vm-mcp reset-chrome   # перезапустить Chrome с чистым профилем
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
57d740f845deff9cc1fe8ad3d5890f8db5d1114b615b37b033edad61da3ab798  hh-vm-mcp
```
