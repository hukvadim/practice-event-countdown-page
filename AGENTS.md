# AGENTS.md — Сторінка події з відліком часу й програмою

Завдання DevGuide: https://devguide.com.ua/practice/event-countdown-page · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- countdown: Таймер відраховує до точного часу події в Києві.
- states: До старту відлік, після старту «Подія триває», після завершення «Подія завершилася», без від’ємних чисел.
- timezone: В різних часових поясах відлік показує той самий час до події.
- schedule: Є 5 пунктів програми та 3 чіткі заглушки спікерів.
- registration: Кнопка та місце проведення навчальні, без справжньої реєстрації.
- responsive: На 375px цифри й кнопки не обрізаються.

Паспорт: `task.slug` = `event-countdown-page`, `task.version` = `1.0.0`.
