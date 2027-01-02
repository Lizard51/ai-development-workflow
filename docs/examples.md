# Примеры / Examples

Это примеры запросов и ожидаемого процесса, а не отчёты о выполненных проектах. / These are illustrative prompts and expected workflows, not completed-project evidence.

## Новое приложение

```text
$ai-development-workflow
Нужно локальное приложение для учёта заказов мастерской.
Один компьютер, несколько статусов заказа, данные должны переживать сбой.
Изучи папку проекта, помоги принять оставшиеся решения и реализуй
согласованный вариант с проверками восстановления данных.
```

После изучения контекста и интервью координатор создаёт для нового приложения отдельные `SPEC.md`, `PLAN.md`, `TASKS.md`, `STATUS.md` и `VALIDATION.md` по шаблонам и фиксирует согласованные требования и план. Размер мастерской сам по себе не делает разработку приложения небольшой правкой. Для небольшого ограниченного объёма работ разделы можно объединять; в существующем проекте используется принятая структура. До реализации координатор проверяет, что тесты сохранности и восстановления падают по ожидаемой причине. Приёмка включает проверку данных после повторного открытия приложения.

## Крупная функция в существующем проекте

```text
$ai-development-workflow
Добавь экспорт заказов в CSV. Сначала посмотри модель данных и текущие
тесты, уточни состав полей и правила экранирования. После согласования
реализуй экспорт и проверь пустые данные, Unicode, кавычки и переносы строк.
```

Агент должен сохранить принятые в проекте соглашения, обновить существующие требования и очередь вместо создания параллельных документов и отделить исходные сбои тестов от новых. Параллельная работа полезна только при независимых задачах и безопасной изоляции.

## Existing project, English prompt

```text
$ai-development-workflow
Add CSV export to the existing order tracker. Inspect its data model and
test suite, clarify field selection and escaping, then implement the agreed
behavior. Verify empty input, Unicode, quotes, and embedded newlines.
```

Expected: inspect first, resolve actual decisions, record the contract, verify failing acceptance tests, implement, and validate the affected flow. Preserve unrelated user changes.

## Проверка результата и замены / Checking outcomes and replacements

Если CSV предназначен для конкретной программы, проверка должна дойти до открытия файла в ней, а не только подтвердить создание файла. При замене старого экспорта проверьте затронутые вызовы, тесты, ссылки и инструкции; изменённую документированную команду выполните в указанном виде или объясните препятствие. Сохраняйте исторические материалы с пометкой об их статусе. Добавляйте проверку отказа или конфликта, если возможна потеря данных или блокировка работы; для небольшой правки достаточно узкой проверки её поведения.

If the CSV is intended for a particular application, verify that it opens there, not merely that a file was created. When replacing the old export, reconcile affected callers, tests, links, and instructions; run a changed documented command exactly as shown or explain what prevented it. Retain historical material with its status clearly marked. Check a failure or conflict when data loss or blocked work is possible; a small edit needs only a focused check of its behavior.

## Как выбирается исполнитель / How the coordinator picks a worker

Профили: координатор — GPT-6.2 Sol High; Luna Medium — узкие задачи; Terra 6.1 Medium — обычная реализация; Sol 6.2 Medium — сложная работа и эскалация. / Profiles: GPT-6.2 Sol High coordinator, Luna Medium for narrow work, Terra 6.1 Medium for routine implementation, and Sol 6.2 Medium for difficult work or escalation.

В примере с CSV координатор может поручить Luna Medium найти текущие тесты, а Terra Medium — реализовать согласованные правила экспорта. Если экспорт требует согласованного снимка данных во время параллельных изменений, Sol Medium можно сразу поручить проектирование проверок и реализацию этой части. Если обычный экспорт не проходит тест, координатор сначала сверяет ожидаемый результат с требованиями и решает, достаточно ли локальной доработки.

For the CSV example, Luna Medium can locate the existing tests and Terra Medium can implement the agreed export behavior. If the export must read a consistent snapshot while data changes concurrently, the coordinator can assign the test design and implementation for that part directly to Sol Medium. If a routine export test fails, the coordinator checks the expected result against the requirements before deciding whether a local correction is enough.

## Консультация и анализ записи / Advice and media assessment

Если тесты экспорта проходят, а программа открывает CSV с неверными столбцами, координатор сначала проверяет разделитель и настройки импорта. Если причина неизвестна и следующую проверку предложить не удаётся, он передаёт Astra исходное требование, пример файла, наблюдаемый результат и уже выполненные проверки. Советник предлагает способ различить возможные причины. Координатор проверяет его до исправления.

If export tests pass but the target application shows the wrong columns, check the delimiter and import settings first. If the discrepancy remains unexplained and no diagnostic check is apparent, give Astra the original requirement, sample file, observed result and prior checks. Verify the proposed diagnosis before editing.

Для оценки рассинхронизации звука и движения в записи игры координатор сразу выбирает Astra. Он проверяет доступ к обеим дорожкам и указывает проверенный отрезок. По одним кадрам можно оценить только изображение.

For a game recording with suspected audio lag, use Astra directly. Confirm access to sound and video and report the interval examined. Frames alone support visual findings only.

## Среда без субагентов / Without delegation

```text
$ai-development-workflow
Реализуй согласованную функцию. Если среда не поддерживает субагентов
или указанные профили моделей, объясни ограничение и продолжай сам.
```

Основной агент выполняет работу последовательно, сохраняя требования, тесты и итоговую проверку. / The coordinator works sequentially while preserving the contract and verification steps.

## Завершение проекта / Closing a project

```text
$ai-development-workflow
Проект полностью завершён. Проверь итоговый результат, найди крупные
временные и архивные материалы, предложи безопасную оптимизацию хранения.
Сохрани исходники, переиспользуемые материалы и способ восстановления.
```

Ожидается инвентаризация и проверка результата до очистки. Агент предлагает точный состав архива и удаляемых файлов, согласует область, проверяет архив по хешам и восстанавливает образец в отдельную папку. Только после этого возможны разрешённые перемещения или удаления. Итоговые пути, способ восстановления и измеренная экономия фиксируются в существующих записях. Если пользователь закончил лишь одну функцию, проект не закрыт.

Expected: inventory and validate the deliverable, preserve reusable sources, identify exact archive and cleanup scope, verify the archive and restore a sample before any authorized relocation or removal, and update existing handoff records with recovery instructions and measured savings. Completing a single feature does not trigger project closure.

For an already-working feature, verify the public entry point and report red as not applicable; do not break working behavior to manufacture a failing test. If testing is blocked, report the exact impediment and available alternative evidence instead of claiming red/green success.
