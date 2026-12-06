# Передача

Обновлено: 2026-12-06 · после приёма заявок с лендинга

## Последний агент

DeepSeek.

## Что сделано

- RISEM HQ добавлен в основное приложение.
- LYS заведена как клиника.
- Роуты `/hq`, `/hq/clinics`, `/hq/billing` отвечают 200.
- Build и тесты проходят.
- Приём заявок с лендинга выложен: `/api/leads`, `/hq/leads`.

## Что проверить следующему

- Создать тестовую клинику через `/hq/clinics`.
- Выставить счёт и отметить оплату.
- Проверить мобильную версию HQ.
- Не трогать прод-данные LYS без подтверждения.

## Зона DeepSeek

`ds84-code/src/app/api/leads/**`, `ds84-code/src/app/(app)/hq/leads/**`, `ds84-code/src/lib/server/hq-leads.ts`.

`ds84-code/src/app/(app)/hq/**`, `ds84-code/src/lib/server/services/hq.ts`, `ds84-code/src/components/hq/**`.

## Зона Claude

Лендинг RISEM — вне `ds84-code`.

## Зона GPT

Прототип на `chatgpt.site` — вне основного приложения.
