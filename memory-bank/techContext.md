# Технічний контекст

Повний опис — у [TECH-STACK.md](../TECH-STACK.md). Тут лише те, що потрібно знати перед роботою.

## Стек одним рядком

Статичний сайт: HTML + CSS + JavaScript без збірки й бекенду. ШІ — MediaPipe Face Landmarker
`0.10.14` (CDN jsDelivr, CPU-делегат). Звук — Web Audio API. Тест — Google Forms в `<iframe>`.

## Як запустити

```bash
cd "/Users/danyakuznietsov/Desktop/AI proctor"
python3 -m http.server 8000
```

Відкрити в Chrome: <http://localhost:8000>. Камера працює лише на `localhost` або `https`.

## Особливості середовища (ПАСТКИ)

- **Python не може стартувати з папки «Робочий стіл» через інструмент `preview_start`**
  (`PermissionError: Operation not permitted` від macOS). Запускати сервер через Bash/термінал.
  [.claude/launch.json](../.claude/launch.json) тільки підключається до вже запущеного сервера на 8000.
- **Node.js не встановлено** → скрипти, що потребують `node`, не запускаються.
- **Вбудований браузер Claude** блокує камеру/мікрофон і повноекранний режим
  (`requestFullscreen` → `Permissions check failed`). Тестувати можна лише підміною
  `navigator.mediaDevices.getUserMedia` (відео з `canvas.captureStream`, звук з `MediaStreamDestination`)
  і прямим викликом функцій. Справжню камеру перевіряє користувач у Chrome.
- Кеш браузера: після змін у JS робити `fetch(file, {cache:'reload'})` і перезавантажувати вкладку.
- Вкладка з `file://` не може навігувати на `http://` — відкривати нову вкладку.

## Структура файлів

```
index.html          екрани: setup → calibration → exam → finished
demo-test.html      локальний демо-тест замість Google Form
css/style.css
js/config.js        ВСІ пороги і ваги (єдине місце налаштувань)
js/logger.js        журнал подій, formatTime/formatSeconds
js/condition.js     "стан, що триває" → подія з тривалістю
js/camera.js        getUserMedia (камера + мікрофон)
js/browser-monitor.js  вкладки, фокус, повноекранний режим
js/face-monitor.js  MediaPipe: обличчя, голова, очі, рот
js/audio-monitor.js детекція голосу, хто говорить
js/calibration.js   5 точок + тиша
js/risk.js          ризик-бал, моменти
js/timeline.js      SVG шкала часу
js/app.js           оркестрація екранів, підсумок, завантаження звіту
```

## Git

Гілка `main`, локальний репозиторій (на GitHub не відправлено).
Автор коміту: Danya Kuznietsov. `.gitignore` відсікає `zvit_*.json` (імена учнів) і `.DS_Store`.
