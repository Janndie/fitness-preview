# PostgreSQL

Примеры используют независимые условные модели и имена. Они иллюстрируют различие между полномочиями роли, правами на строку, оптимистичной блокировкой и уникальностью событий.

## Политика владельца

Контекст транзакции задаёт доверенный сервер после проверки сессии. Отсутствующее или сброшенное значение даёт NULL и не открывает строки. USING ограничивает область изменения, а WITH CHECK проверяет результат.

```sql
ALTER TABLE review_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE review_items FORCE ROW LEVEL SECURITY;

CREATE POLICY own_review_items ON review_items
  TO reviewer_runtime
  USING (owner_key = NULLIF(current_setting('review.owner_key', true), '')::uuid)
  WITH CHECK (owner_key = NULLIF(current_setting('review.owner_key', true), '')::uuid);
```

## Права на столбцы и проверка версии

Права на обновление ограничены содержимым и ревизией. При конкурентном изменении условие ревизии перестаёт выполняться, и отсутствие строки в RETURNING сигнализирует вызывающему коду о необходимости сверки.

```sql
GRANT SELECT ON note_cards TO notes_runtime;
GRANT UPDATE (body, revision) ON note_cards TO notes_runtime;

UPDATE note_cards
SET body = $3, revision = revision + 1
WHERE card_key = $1 AND owner_key = $2 AND revision = $4
RETURNING revision;
```

## Уникальность события награды

Уникальность ограничена владельцем. Запись событий и сохранение соответствующего снимка выполняются атомарно. Источник событий остаётся основой для повторного пересчёта.

```sql
ALTER TABLE sample_reward_log
  ADD CONSTRAINT one_reward_event_per_owner UNIQUE (owner_key, event_key);
```
