# web

Структура сайта:

```
web/
  index.html          экран «Добавь на экран Домой» + iframe с игрой
  manifest.json       PWA (standalone, landscape)
  Retrogression.ttf   шрифт для экрана инструкции
  icon-180.png        иконка для iPhone
  icon-192.png
  icon-512.png
  game/               сюда кладётся экспорт Godot Web
```

## Экспорт игры

1. Установи **Web export templates** в Godot: Editor → Manage Export Templates.
2. Project → Export → Add… → **Web**.
3. В настройках Web обязательно выключи **Thread Support** — GitHub Pages не отдаёт COOP/COEP, с тредами игра не запустится.
4. В поле **Head Include** вставь, чтобы убрать заставку Godot:

```html
<style>#status{background:#000!important}#status-splash,#status-progress{display:none!important}</style>
```

5. Export path: `web/game/index.html`.
6. Export Project.

После экспорта в `web/game/` появятся `index.html`, `index.js`, `index.wasm`, `index.pck` и служебные файлы. Обёртка грузит именно `game/index.html`.

## GitHub Pages (Actions)

В `web/` уже лежит `.gdignore`, чтобы Godot не импортировал сам сайт и не создавал `.import` рядом с экспортом. Не удаляй его.

Деплой идёт через **GitHub Actions**: `.github/workflows/pages.yml`. Он собирает сайт из корня и публикует в Pages — так обходятся Jekyll и пропажа `.js`/worklet-файлов.

1. Settings → Pages → Source: **GitHub Actions** (не «Deploy from a branch»).
2. Любой push в `main` запускает сборку.
3. Ссылка: `https://<user>.github.io/<repo>/`.
4. `.nojekyll` тоже оставлен — на всякий случай.

## iPhone

- Открой ссылку в **Safari**.
- «Поделиться» → «На экран „Домой“».
- Открой иконку с домашнего экрана — игра запустится **standalone**, без панелей Safari.
- В Safari показывается чёрный экран с инструкцией и кнопкой **«добавила!»**.

## Ноутбук / Android

Экран инструкции не показывается — сразу игра, плюс кнопка fullscreen в правом верхнем углу.

## Мелочи

- Первая реплика в игре появляется через **3 секунды** после старта сцены.
- Шрифт письма и экрана инструкции — **Retrogression**.
- Если меняешь иконку — обнови `icon-180.png`, `icon-192.png`, `icon-512.png` и `apple-touch-icon` в `index.html`.
