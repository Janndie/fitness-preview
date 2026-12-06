# Frontend

Семь фрагментов React и TypeScript. Имена параметров, входные типы и отдельные детали отображения упрощены для портфолио. Каждый блок показывает одну часть реализации.

## 1. Граница ошибок раздела

Граница сохраняет доступ к остальному интерфейсу при сбое раздела. При ошибке ленивой загрузки используется явная перезагрузка. Сообщение фиксировано и не зависит от содержимого исключения.

```tsx
import { Component, type ReactNode } from 'react';

type Props = { children: ReactNode; onFailure(): void };

export class FeatureBoundary extends Component<Props, { failed: boolean }> {
  state = { failed: false };

  static getDerivedStateFromError() {
    return { failed: true };
  }

  componentDidCatch() {
    this.props.onFailure();
  }

  render() {
    if (!this.state.failed) return this.props.children;

    return (
      <section role="alert">
        <h2>Не удалось открыть раздел</h2>
        <p>После перезагрузки проверьте записи, сохранение которых не было подтверждено.</p>
        <button onClick={() => window.location.reload()}>Перезагрузить</button>
      </section>
    );
  }
}
```

## 2. График с пропусками

Шкала X привязана ко времени тренировки. Пропуск измерения разрывает линию, нулевое значение остаётся точкой. Точки с одним и тем же временем на шкале отображаются по центру, если других временных отметок нет.

```tsx
type Point = { key: string; time: number; value: number | null };

export function ProgressSeries({ points }: { points: readonly Point[] }) {
  const values = points.flatMap(point => point.value === null ? [] : [point.value]);
  if (!values.length) return <p>Нет измерений за выбранный период.</p>;

  const first = points[0]!.time;
  const last = points.at(-1)!.time;
  const max = Math.max(1, ...values);
  const x = (time: number) => last === first ? 180 : 42 + (time - first) / (last - first) * 276;
  const y = (value: number) => 180 - value / max * 145;

  return (
    <svg viewBox="0 0 360 200" role="img" aria-label="Динамика тренировок">
      {points.map(({ key, time, value }, index) => {
        if (value === null) return null;
        const previous = points[index - 1];
        return (
          <g key={key}>
            {previous && previous.value !== null && (
              <line x1={x(previous.time)} y1={y(previous.value)}
                x2={x(time)} y2={y(value)} stroke="currentColor" />
            )}
            <circle cx={x(time)} cy={y(value)} r="4"><title>{value}</title></circle>
          </g>
        );
      })}
    </svg>
  );
}
```

## 3. Отрисовка 3D по видимости

Цикл получает от рендера признак необходимости следующего кадра. Если сцена статична, новый кадр запрашивается при изменении состояния или видимости. Здесь приведена часть контроллера кадра сцены-компаньона.

```ts
function visibleFrames(node: HTMLElement, draw: (time: number) => boolean) {
  let frame: number | null = null;
  let disposed = false;
  let visible = typeof IntersectionObserver === 'undefined';
  const canDraw = () => !disposed && visible && !document.hidden;

  function invalidate() {
    if (frame !== null || !canDraw()) return;
    frame = requestAnimationFrame(time => {
      frame = null;
      if (canDraw() && draw(time)) invalidate();
    });
  }

  function stop() {
    if (frame !== null) cancelAnimationFrame(frame);
    frame = null;
  }

  function sync() {
    if (canDraw()) invalidate();
    else stop();
  }

  const observer = typeof IntersectionObserver === 'undefined' ? null :
    new IntersectionObserver(([entry]) => {
      visible = Boolean(entry?.isIntersecting);
      sync();
    });

  observer?.observe(node);
  document.addEventListener('visibilitychange', sync);
  invalidate();

  return {
    invalidate,
    dispose() {
      disposed = true;
      stop();
      observer?.disconnect();
      document.removeEventListener('visibilitychange', sync);
    },
  };
}
```

## 4. Освобождение общих ресурсов Three.js

Несколько мешей одной сцены могут ссылаться на один материал или одну геометрию. Фрагмент освобождает геометрии и материалы, которыми владеет выгружаемая сцена. В полной реализации отдельно учитываются текстуры, скелеты и данные изображений.

```ts
import type { BufferGeometry, Material, Mesh, Object3D } from 'three';

function disposeSceneMeshes(root: Object3D) {
  const geometries = new Set<BufferGeometry>();
  const materials = new Set<Material>();

  root.traverse(object => {
    const mesh = object as Partial<Mesh>;
    if (mesh.geometry) geometries.add(mesh.geometry);
    if (Array.isArray(mesh.material)) {
      for (const material of mesh.material) materials.add(material);
    } else if (mesh.material) {
      materials.add(mesh.material);
    }
  });

  for (const material of materials) material.dispose();
  for (const geometry of geometries) geometry.dispose();
}
```

## 5. Чтение потока ассистента

Граница HTTP-чанка может проходить внутри символа UTF-8 или внутри события. Декодирование ведётся с сохранением состояния, а частичный кадр остаётся в буфере. Проверка сообщения и определение завершающего события передаются как функции. Для примера выбраны кадры SSE с LF-разделителями.

```ts
async function readFrames<Event>(
  response: Response,
  signal: AbortSignal,
  parse: (data: string) => Event,
  completed: (event: Event) => boolean,
  onEvent: (event: Event) => void,
  maxBufferedChars: number,
) {
  const reader = response.body?.getReader();
  if (!reader) throw new Error('Ответ не получен');

  const decoder = new TextDecoder();
  let buffer = '';
  let complete = false;
  const cancel = () => { void reader.cancel().catch(() => {}); };
  signal.addEventListener('abort', cancel, { once: true });

  try {
    while (true) {
      signal.throwIfAborted();
      const chunk = await reader.read();
      signal.throwIfAborted();
      if (chunk.done) break;

      buffer += decoder.decode(chunk.value, { stream: true });
      let end: number;
      while ((end = buffer.indexOf('\n\n')) >= 0) {
        const frame = buffer.slice(0, end);
        if (frame.length > maxBufferedChars) throw new Error('Событие слишком велико');
        buffer = buffer.slice(end + 2);
        const data = frame.split('\n').filter(line => line.startsWith('data: '))
          .map(line => line.slice(6)).join('\n');

        if (!data) continue;
        const event = parse(data);
        complete ||= completed(event);
        onEvent(event);
      }
      if (buffer.length > maxBufferedChars) throw new Error('Событие слишком велико');
    }
    if (!complete || buffer.trim()) throw new Error('Связь прервалась. Проверьте историю беседы.');
  } finally {
    signal.removeEventListener('abort', cancel);
    await reader.cancel().catch(() => {});
    reader.releaseLock();
  }
}
```

## 6. Пакетирование событий мобильного жеста

Последнее смещение записывается в ref. Обновление CSS происходит один раз за кадр. При завершении жеста ожидающее смещение применяется сразу, чтобы переход начался из актуальной позиции.

```tsx
import { useEffect, useRef } from 'react';

function useBatchedOffset(paint: (offset: number) => void) {
  const frame = useRef<number | null>(null);
  const pending = useRef(0);
  const latestPaint = useRef(paint);
  useEffect(() => { latestPaint.current = paint; }, [paint]);

  useEffect(() => () => {
    if (frame.current !== null) cancelAnimationFrame(frame.current);
    frame.current = null;
  }, []);

  function flush() {
    if (frame.current === null) return;
    cancelAnimationFrame(frame.current);
    frame.current = null;
    latestPaint.current(pending.current);
  }

  function schedule(offset: number) {
    pending.current = offset;
    if (frame.current !== null) return;
    frame.current = requestAnimationFrame(() => {
      frame.current = null;
      latestPaint.current(pending.current);
    });
  }

  return { schedule, flush };
}
```

## 7. Оптимистичная проекция

Серверный снимок и локальная очередь дают временное представление экрана. Здесь выделена ветка для обычного подхода. Проверка ключа поддерживает переходный момент, когда серверный снимок уже содержит запись, а операция ещё присутствует в очереди.

```ts
type SetView = { key: string; timestamp: string };
type Group = { key: string; sets: readonly SetView[] };
type Pending = { groupKey: string; set: SetView };

function projectGroups(groups: readonly Group[], pending: readonly Pending[]): Group[] {
  const copies = groups.map(group => ({ ...group, sets: [...group.sets] }));
  for (const operation of pending) {
    const group = copies.find(candidate => candidate.key === operation.groupKey);
    if (group && !group.sets.some(set => set.key === operation.set.key)) {
      group.sets.push(operation.set);
    }
  }
  return copies;
}
```
