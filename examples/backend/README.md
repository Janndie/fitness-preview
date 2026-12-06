# Backend

Девять изолированных фрагментов. Локальные имена, формы данных и сообщения изменены. Параметры ограничений передаются извне, чтобы показать механизм без рабочей конфигурации.

## 1. Tool Calling и строгая валидация

Пример инструмента чтения. Доступный период проверяется на сервере. Поиск владельца выполняет переданная серверная обёртка, а аргументы модели содержат только параметры чтения.

```ts
import { tool } from 'ai';
import { z } from 'zod';

type Totals = { daysWithEntries: number; energy: number | null };

function diarySummaryTool(
  signal: AbortSignal,
  today: () => string,
  readForSessionOwner: (from: string, through: string) => Promise<Totals>,
) {
  return tool({
    description: 'Прочитать сводку дневника за период.',
    inputSchema: z.object({ from: z.iso.date(), through: z.iso.date() }).strict(),
    async execute({ from, through }) {
      signal.throwIfAborted();
      if (from > through || through > today()) throw new Error('Недопустимый период');
      return readForSessionOwner(from, through);
    },
  });
}
```

## 2. Потоковая передача текста

Фрагмент цикла обработки потока SDK. Ошибка провайдера завершает чтение. Перед каждой передачей проверяются отмена и ограничение суммарного объёма. Периодическая запись даёт возможность продолжить работу с частичным ответом в истории.

```ts
type Part = { type: 'text-delta'; text: string }
  | { type: 'error'; error: unknown }
  | { type: 'other' };

async function forwardText(
  parts: AsyncIterable<Part>,
  signal: AbortSignal,
  limits: { maxChars: number; checkpointMs: number },
  appendToView: (delta: string) => void,
  checkpoint: (text: string) => Promise<boolean>,
) {
  let text = '';
  let savedAt = Date.now();

  for await (const part of parts) {
    signal.throwIfAborted();
    if (part.type === 'error') throw part.error;
    if (part.type !== 'text-delta') continue;
    if (text.length + part.text.length > limits.maxChars) throw new Error('Ответ слишком велик');

    if (Date.now() - savedAt >= limits.checkpointMs) {
      if (!await checkpoint(text)) throw new DOMException('Генерация остановлена', 'AbortError');
      savedAt = Date.now();
    }
    text += part.text;
    appendToView(part.text);
  }
  return text;
}
```

## 3. Human-in-the-loop

Выдержка из подтверждения действия, выполняемая в уже открытой транзакции владельца. Блокировка строки сериализует повторные подтверждения. Если применение завершится ошибкой, то транзакция откатит и эффект, и изменение статуса.

```ts
type Review = { state: 'pending' | 'accepted' | 'rejected'; draft: unknown };

interface ReviewTransaction {
  lockForOwner(reviewId: string, owner: string): Promise<Review | null>;
  markAccepted(reviewId: string, owner: string): Promise<void>;
}

async function confirm(
  tx: ReviewTransaction,
  owner: string,
  id: string,
  apply: (tx: ReviewTransaction, owner: string, draft: unknown) => Promise<void>,
) {
  const review = await tx.lockForOwner(id, owner);
  if (!review) throw new Error('Предложение недоступно');
  if (review.state === 'accepted') return { repeated: true };
  if (review.state !== 'pending') throw new Error('Предложение закрыто');

  await apply(tx, owner, review.draft);
  await tx.markAccepted(id, owner);
  return { repeated: false };
}
```

## 4. WebAuthn

Проверка подписи через SimpleWebAuthn с ожидаемыми параметрами, известными серверу. В основном приложении этому шагу предшествуют потребление challenge, проверка назначения запроса и загрузка допустимого ключа.

```ts
import { verifyAuthenticationResponse } from '@simplewebauthn/server';

type Verification = Parameters<typeof verifyAuthenticationResponse>[0];

async function verifyAssertion(
  response: Verification['response'],
  credential: Verification['credential'],
  expected: { challenge: string; origin: string; rpId: string },
) {
  const result = await verifyAuthenticationResponse({
    response,
    credential,
    expectedChallenge: expected.challenge,
    expectedOrigin: expected.origin,
    expectedRPID: expected.rpId,
    requireUserVerification: true,
  });
  if (!result.verified) throw new Error('Проверка ключа не пройдена');
  return result.authenticationInfo.newCounter;
}
```

## 5. Владение и транзакционный контекст

Фрагмент выполняется после проверки сессии в том же соединении и транзакции. Локальный контекст используется политиками строк. Запрос дополнительно проверяет владельца явно. Имена SQL демонстрационные и независимы от реальной схемы.

```sql
SELECT set_config('review.owner_key', $1, true);

SELECT id, title
FROM sample_documents
WHERE id = $1 AND owner_key = $2;
```

## 6. Повтор до проверки версии

Фрагмент серверной ветки записи подхода. Сначала проверяется подтверждённая операция с тем же ключом в области владельца. При совпадении нагрузки сервер возвращает текущее состояние. Версия проверяется для новой операции.

```ts
type Preconditions = {
  receipt: { payloadMatches: boolean } | null;
  expectedRevision: number;
  currentRevision: number;
  editable: boolean;
};

function disposition(input: Preconditions): 'replay' | 'apply' {
  if (input.receipt) {
    if (!input.receipt.payloadMatches) throw new Error('Ключ занят другой операцией');
    return 'replay';
  }
  if (!input.editable || input.currentRevision !== input.expectedRevision) {
    throw new Error('Требуется сверка с сохранённой версией');
  }
  return 'apply';
}
```

## 7. Outbox и порядок восстановления

Outbox хранится на клиенте. Этот фрагмент показывает границу между полученным подтверждением сервера и изменением клиентской очереди. Вызывающая сторона уже сверила подтверждённую операцию и сериализует изменение очереди. При ошибке записи зависимой операции предшественник остаётся доступен для повтора.

```ts
type Queued = { key: string; revision: number; predecessor?: string };

async function advanceOutbox(
  parent: Queued,
  children: readonly Queued[],
  acknowledgedRevision: number,
  save: (entry: Queued) => Promise<void>,
  remove: (key: string) => Promise<void>,
) {
  if (children.length && acknowledgedRevision !== parent.revision + 1) {
    throw new Error('Требуется сверка с сохранённой версией');
  }
  for (const child of children) {
    await save({ key: child.key, revision: acknowledgedRevision });
  }
  await remove(parent.key);
}
```

## 8. Пересчёт RPG

Порядок записей стабилен даже при совпадении времени. Актуальность снимка проверяется сразу по двум версиям. При промахе пересчитывается производное состояние в транзакции, удерживающей блокировку состояния владельца.

```ts
type Source = { startedAt: string; tieBreakKey: string };
type Snapshot<T> = { computedRevision: string; rulesVersion: number; value: T };

function currentSnapshot<T>(
  snapshot: Snapshot<T> | null,
  revision: string,
  activeRules: number,
): Snapshot<T> | null {
  return snapshot?.computedRevision === revision && snapshot.rulesVersion === activeRules
    ? snapshot
    : null;
}

function orderedSource<T extends Source>(records: readonly T[]): T[] {
  return [...records].sort((a, b) =>
    a.startedAt.localeCompare(b.startedAt) || a.tieBreakKey.localeCompare(b.tieBreakKey));
}
```

## 9. Граница транзакции

Одна операция использует одно соединение. Если откат не удался, драйверу передаётся признак неисправности соединения при освобождении. Предварительные проверки серверной роли и настройка контекста принадлежат вызывающему слою в этом фрагменте.

```ts
import type { Pool, PoolClient } from 'pg';

async function transaction<T>(pool: Pool, run: (client: PoolClient) => Promise<T>) {
  const client = await pool.connect();
  let broken = false;

  try {
    await client.query('BEGIN');
    const result = await run(client);
    await client.query('COMMIT');
    return result;
  } catch (error) {
    try {
      await client.query('ROLLBACK');
    } catch {
      broken = true;
    }
    throw error;
  } finally {
    client.release(broken);
  }
}
```
