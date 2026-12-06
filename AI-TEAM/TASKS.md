# Задачи

Формат: ID · статус · owner · зона · описание.

## В работе

- RISEM-HQ-001 · in_progress · DeepSeek · `src/app/(app)/hq`, `src/lib/server/services/hq.ts` · внутренняя CRM: клиники, счета, оплаты, функции.
- RISEM-LANDING-001 · in_progress · Claude · лендинг RISEM.
- RISEM-PROTO-001 · in_progress · GPT · прототип CRM на chatgpt.site.

## Дальше

- RISEM-MED-001 · pending · ? · справочники аппаратов/препаратов и параметры процедур в карте клиента (ТЗ: `docs/AESTHETIC-PROCEDURE-FIELDS.md`).

- RISEM-HQ-004 · done · DeepSeek · `src/app/api/leads`, `src/app/(app)/hq/leads`, `HqLead` · приём заявок с лендинга.
- RISEM-HQ-002 · pending · ? · тест создания клиники, счёта и оплаты в HQ.
- RISEM-HQ-003 · pending · ? · тарифы и лимиты клиник.
- RISEM-UX-001 · pending · ? · финальная приёмка модальных окон и мобильной версии.
- RISEM-DOC-001 · pending · ? · инструкция владельцу по HQ.

## Готово

- RISEM-MED-001 · MVP · DeepSeek · карта лица: зоны, процедуры, дозы/проходы, история в карточке клиента.

- RISEM-LYS-007 · done · DeepSeek · электронные согласия: ссылка, публичная подпись, запись в MedicalConsent.

- RISEM-LYS-006 · done · DeepSeek · конструктор цепочки напоминаний (SMS/Push, часы до визита).

- RISEM-LYS-004 · done · DeepSeek · embed-виджет онлайн-записи.
- RISEM-LYS-005 · done · DeepSeek · единый центр сообщений с фильтрами.
- RISEM-GH-001 · done · DeepSeek · CI, Dependabot, CodeQL, PR template.

- RISEM-HQ-006 · done · DeepSeek · автопродления: счёт за 7 дней, напоминание за 3 дня, просрочка.
- RISEM-HQ-007 · done · DeepSeek · health score клиник в воронке.
- RISEM-HQ-008 · done · DeepSeek · read-only AI API для Claude/GPT.
- RISEM-LANDING-002 · done · DeepSeek · форма лендинга → `/api/leads` + CSP, проверено в браузере.

- RISEM-HQ-005 · done · DeepSeek · Kanban клиник, сохранённые виды, timeline активности.

- RISEM-HQ-004 · done · DeepSeek · приём заявок с лендинга в HQ.

- RISEM-LYS-001 · done · DeepSeek · календарь неделя/месяц в стиле RISEM.
- RISEM-LYS-002 · done · DeepSeek · склад: исправлена сетка и поиск.
- RISEM-LYS-003 · done · DeepSeek · оплата визита проверена на тестовой записи.
