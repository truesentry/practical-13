# ПР13. Три тести кешу без Redis і БД

**Тараненко Данило Сергійович · КНК-23**

Файл з тестами — [test/project-summary.service.spec.ts](test/project-summary.service.spec.ts).

## Запуск і результати

Для перевірки використано Node.js v22.24.0. Залежності встановлено командою `npm ci`.

| Запуск після виконання завдань | Команда | Результат |
| --- | --- | --- |
| Перший | `npm run check` | Перевірка типів без помилок, Jest — PASS (3/3) |
| Повторний | `npm test` | Jest — PASS (3/3) |

## Відповіді на запитання

**Cache miss. Як перевірено читання та TTL?**

Коли кеш повертає `undefined`, перевірка `expect(repo.getSummary).toHaveBeenCalledWith(7)` підтверджує читання даних проєкту 7. Вираз `expect(cache.set).toHaveBeenCalledWith('project-summary:7', summary, 30)` перевіряє ключ, отримані дані та переданий TTL у 30 секунд.

**Cache hit. Як доведено, що репозиторій не читали?**

`expect(repo.getSummary).not.toHaveBeenCalled()` перевіряє, що сервіс жодного разу не звернувся до репозиторію. Додатково `expect(cache.set).not.toHaveBeenCalled()` підтверджує, що сервіс не перезаписав дані в кеші.

**Інвалідація. Який ключ видаляємо?**

Виклик `invalidate(7)` має видалити ключ `project-summary:7`. Перевірка `toHaveBeenCalledWith` звіряє ключ, а `toHaveBeenCalledTimes(1)` підтверджує, що сервіс викликав `cache.del` рівно один раз.

**Чому PASS не доводить правильність підключення до Redis?**

У `TestingModule` через `overrideProvider` підмінено кеш і репозиторій. Справжній `ProjectSummaryService` працює з тестовим кешем на `Map`, який не встановлює мережевих з’єднань і не видаляє записи після завершення TTL. Щоб перевірити підключення та фактичний час зберігання даних, потрібен інтеграційний тест зі справжнім Redis.
