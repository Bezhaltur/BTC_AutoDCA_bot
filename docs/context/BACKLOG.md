# Единый roadmap и задачи

Это предлагаемый порядок работы, не разрешение на исполнение. Статусы — в [STATUS](STATUS.md), требования — [PRODUCT](PRODUCT.md), контракты — [CONTRACTS](CONTRACTS.md). Не использовать номер финансового этапа как прогресс всего продукта.

| ID | Задача и результат | Зависимости / критерий | Роль |
|---|---|---|---|
| CTX-01 | Один контекст v4: C1 и восемь локальных документов сверены; review исходного v4 REJECT; Corrective 01 и независимое повторное review известного scope, Bootstrap 2H delta или отдельное разрешённое разрешение конфликта до замены политики | Не повторять общую инвентаризацию; сохранить локальные решения; independent review + human security review AGENTS/полномочий, owner acceptance | Coordinator, Analyst, Reviewer |
| ARCH-01 | Карта функций и минимальные контракты | P-01…15 покрыты; текущие vs целевые свойства; финансовая совместимость явно подтверждена или NOT_PROVEN | Architect |
| UI-02 | User Journey Specification → information architecture → design/prototype → разрешённая mock реализация | Утверждённое разделение UI, референс как guidance, existing/mock/backend-dependent сценарии; без финансового backend | Designer, Coder, QA |
| HOST-01 | Выбор модели self-hosted Mini App | Проверка доступа с телефона, HTTPS, identity, trust и сложности установки; без реальных секретов | Architect |
| DCA-01 | Календарное/интервальное расписание; требования исторического симулятора | SCHEDULE, DST, месяц, пропуски; авторизованный датасет, воспроизводимая методология, equal-budget, разные даты старта, цены/fees; синтетические сценарии; не расширяет финансовые полномочия | Researcher/Coder |
| ALERT-01 | Настраиваемые ценовые уведомления и предложения досрочной покупки | P-14/P-15; MARKET/ALERTS/EVENTS; mock UI и правила независимо, исполнение только после AUTH/SCHEDULE и решения о бюджете; stale/duplicate/expiry tests | Researcher, Designer, Coder, QA |
| APP-01 | Общие операции управления планами | PLAN, AUTH, IDENTITY; версия, pause/edit/delete; интеграция с финансовой частью только после разрешения | Coder, Reviewer |
| ACC-01 | Модель истории и аналитики | ACCOUNTING, MARKET; источники затрат/fees, неполные данные, корректная миграция, без дублирования credit; mock-работа независима | Architect, Coder, QA |
| FIN-27 | Stage 27: сохранить принятый Corrective 02 R2 и остановленную Remaining Conformance Assessment | Не возобновлять заблокированное; S4 V1/R1 original и residual scope не восстановлены; Corrective 03 не разрешён; operational activation отдельно | Financial Coder/Reviewer |
| AUTO-01 | Готовый агентный workflow | Один разрешённый нефинансовый pilot, Plus, нет API-расходов, tests/review/human gate, без запрещённых действий. Не блокирует UI | Automation specialist |
| INT-01 | Интеграция вертикального среза | Общие контракты и независимо принятые кандидаты; synthetic end-to-end от плана до истории | QA/Integration |
| REL-01 | Первый полноценный релиз | P-01…15, финансовая приёмка, CI, установка, миграция, пользовательская проверка, разрешённые merge/deployment/runtime verification | Coordinator, Owner |

Порядок: CTX-01 и ARCH-01; UI-02 (mock) и DCA-01 (исследование) могут идти в рамках уже разрешённого scope. HOST-01 и AUTO-01 ограничены конкретными практическими вопросами и идут параллельно. APP-01/ACC-01 — после применимых контрактов; финансовую интеграцию и релиз не разблокировать за счёт mock. ALERT-01 проектируется параллельно с UI-02 и DCA-01; автоматическое исполнение по ценовым сигналам не входит в задачу. Дополнительные активы, провайдеры, автоматические адаптивные стратегии — после релиза. Цели накоплений и симулятор сохраняются в roadmap, сроки уточняются; RU/EN и два графика учитывать в UI с начала проектирования.

Существующий Stage 27 backlog: [исходный BACKLOG](https://github.com/Bezhaltur/BTC_AutoDCA_bot/blob/cc0f810bbc8820be9afe0e3ab3b90bf8bf5b21a0/docs/context/BACKLOG.md). Сохраняет четыре группы race regressions, retry gap, cancellation/restart/contended SQLite и полное ревью. Сопоставить с позднейшими принятыми решениями, не возобновлять заблокированные проверки. Обязательный context CI check ранее планировался, не реализован; критерии: обязательные документы, относительные ссылки и evidence-backed STATUS/HANDOFF updates; не делать отдельным блокером разработки. Любые изменения CI — отдельное разрешение и human security review.

Ручная разовая покупка вне расписания — отдельная продуктовая возможность с открытым сроком релиза; уточнить в ARCH-01 без разрешения финансовой реализации.
