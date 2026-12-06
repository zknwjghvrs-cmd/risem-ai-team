# GitHub: подключение и Project-доска

## 1. Создать репозиторий

Приватный, имя `risem`.

Репозиторий уже создан:

https://github.com/zknwjghvrs-cmd/risem

Публичная копия только с координацией (без кода):

https://github.com/zknwjghvrs-cmd/risem-ai-team

```bash
cd ds84-code
git remote add origin git@github.com:zknwjghvrs-cmd/risem.git
git branch -M main
git push -u origin main
```

## 2. Project

Создан:

https://github.com/users/zknwjghvrs-cmd/projects/1

Название: RISEM.

В нём есть Board-вид с колонками Todo / In Progress / Done.

Колонки:

- Backlog
- In Progress
- Review
- Done
- Blocked

## 3. Задачи

Каждая задача — Issue по шаблону `.github/ISSUE_TEMPLATE/task.yml`.
Issue добавляется на Project, owner указывается в карточке.

## 4. Правила веток

```text
main              — только проверенное
claude/*          — Claude
gpt/*             — GPT
deepseek/*        — DeepSeek
```

PR в `main` только после build + tests.

## 5. Кто деплоит

Прод деплоит только DeepSeek или человек с доступом.
Claude и GPT готовят ветку/патч и пишут отчёт в `AI-TEAM/HANDOFF.md`.

## 6. Если GitHub-доступа нет

Передать агенту папку `AI-TEAM` и `agent-brief.md`.
Агент возвращает отчёт и файлы, интегратор переносит их в репозиторий.
