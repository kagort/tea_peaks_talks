# GitHub Pages · 30 декабря 2026 года

[Репозиторий](https://github.com/kagort/tea_peaks_talks) · [Инцидент GitHub Actions](https://www.githubstatus.com/incidents/7tc25rmr251l) · [Обращение в поддержку](https://support.github.com/contact)

Снимок сделан около 20:11 UTC (23:11 МСК). Для обращения используйте [текст заявки](ticket.txt) и [копию workflow](pages.yml.txt). Статус в тексте заявки зафиксирован в 20:07 UTC. Архив сам по себе никуда не отправлялся.

## Переписка и диагностика

- [Исходные рекомендации](initial-message.txt), [первый ответ поддержки](support-01.md), [черновик ответа](draft.txt), [второй ответ поддержки](support-02.md).
- [Фрагмент журнала из переписки](logs/runner-message.txt) и [результаты отмены №48](logs/cancel-52818836924.txt).
- [Настройки Pages](api/pages.json) и [сводка инцидента](api/incident.json). Влияние инцидента на стандартные ubuntu-latest не подтверждено.
- [Проверочная локальная сборка](logs/local-build.txt) прошла успешно на f582320. Команда `bundle exec github-pages build --source . --destination <temporary-output>`. Временный путь заменён в журнале. Папка _support отсутствовала в результате сборки.
- Сообщение GitHub для aaf5627 при просмотре изменений — «Some content is hidden. Large Commits have some content hidden by default. Use the searchbox below for content that may be hidden.»

## Запуски

В api/ находятся выбранные поля GitHub REST API или ответы об ошибке. В logs/ файлы с номерами запусков содержат ответы GitHub CLI на запросы журналов. Полные журналы выполнения были недоступны.

| Запуск | Коммит | Состояние при сохранении |
|---|---|---|
| [Pages №48](api/52818836924.txt) | aaf5627 | Первая попытка отменена, повторная в очереди. [Задания](api/52818836924-jobs.json) |
| [Publish №1](api/52825234831.txt) | d6b1bf3 | HTTP 404 |
| [Publish №2](api/52826815365.txt) | fd7a8b5 | HTTP 404 |
| [Publish №3](api/52827395741.txt) | fd7a8b5 | HTTP 404 |
| [Pages №49](api/52829244486.txt) | f582320 | В очереди. [Задания](api/52829244486-jobs.json) |
| [Publish №4](api/52829246693.txt) | f582320 | В очереди. [Задания](api/52829246693-jobs.json) |

HTTP 404 означает, что API не вернул данные запуска. Причина неизвестна. Время и состояние в файлах относятся к моменту проверки.
