# Мониторинг ошибок

Подключён лёгкий Sentry/GlitchTip-совместимый клиент без SDK:

- `src/lib/server/monitor.ts`
- `src/instrumentation.ts` (`onRequestError`)

Включается переменной на сервере:

```text
SENTRY_DSN=https://public@host/project
```

или:

```text
GLITCHTIP_DSN=https://public@host/project
```

Если DSN не задан — ошибки пишутся в `console.error` и journal, наружу ничего не уходит.

## Branch protection

На бесплатном приватном репозитории GitHub **не применяет** branch protection/rulesets.
Для реальной защиты `main` нужно:

- перевести репозиторий на GitHub Team/Enterprise, либо
- сделать репозиторий публичным (не рекомендуется), либо
- использовать GitHub Pro для приватных репозиториев.

До этого защита остаётся процессной: PR + CI + ручной деплой.
