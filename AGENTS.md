# Інструкції для ШІ-асистентів у цьому репозиторії

Цей файл читають агенти для коду (перелік сумісних — на https://agents.md). Людям він теж корисний:
коротка пам'ятка, як тут усе влаштовано.

**Ви поповнюєте цей файл самі, від заняття до заняття** (блок «AI у цій темі» наприкінці кожного заняття
підкаже, що додати). На останньому занятті курсу агент працюватиме з репозиторієм, у якому вже є
весь ваш контекст.

## Що це за репозиторій

Навчальний репозиторій курсу DevOps. Автор — початківець, вчиться.

## Правила

1. **Нічого не застосовуй сам.** Пропонуй команду й пояснюй, що вона змінить; запускає людина.
2. **Перевіряй, а не вгадуй.** Після змін — запусти перевірку (`make check`) і покажи вивід.
3. **Жодних секретів у git і в промптах.** Ключі, паролі, токени — ніколи.

## Архітектура

<!-- заповнюється по ходу курсу -->

## Відомі пастки

<!-- заповнюється по ходу курсу -->

## Git

- HW work happens on branch hw-NN: HW 2 starts from tag lessons/02-start, later HWs start
  from my main with lessons/NN-start merged in. I never commit directly to main.
- Changes reach main only through a PR inside my fork, merged with "Create a merge commit".
- I bring my branch up to date with rebase, not merge; never `git push --force`
  (only `--force-with-lease`, and only on my own branch).
- One logical change per commit; subject in imperative mood, 10–72 characters, in English.
- Context: docs/process-review.md is the review of my team's process that I start from.
