# AI Proctor

Інтелектуальна система виявлення списування під час онлайн-тестування (шкільний проєкт / МАН).
Статичний сайт: HTML + CSS + JavaScript, ШІ працює в браузері (MediaPipe), без бекенду.

## Memory bank

На початку роботи **прочитай**:
1. [memory-bank/projectbrief.md](memory-bank/projectbrief.md) — мета і рішення
2. [memory-bank/activeContext.md](memory-bank/activeContext.md) — де зараз і що далі
3. [memory-bank/progress.md](memory-bank/progress.md) — що зроблено і перевірено

За потреби: [systemPatterns.md](memory-bank/systemPatterns.md) (архітектура, рішення «чому»),
[techContext.md](memory-bank/techContext.md) (запуск і пастки середовища),
[TECH-STACK.md](TECH-STACK.md) (повний стек).

Після значної зміни **онови** `activeContext.md` і `progress.md`; нове рішення — у `systemPatterns.md`.
Правила ведення — в [memory-bank/README.md](memory-bank/README.md).

## Правила проєкту

- Спілкуємось **українською**: у чаті, коментарях коду, текстах інтерфейсу.
- Автор — початківець: пояснювати просто, не додавати зайвих інструментів і залежностей.
- Усі пороги і ваги — лише в `js/config.js`.
- Приватність: відео й аудіо не записувати і нікуди не надсилати.
- Система лише позначає підозрілі моменти — рішення за людиною.
- Сервер запускати через термінал: `python3 -m http.server 8000` (див. пастки в techContext.md).
- Не комітити звіти `zvit_*.json` (імена учнів).
