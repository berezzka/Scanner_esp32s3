# Issue tracker

Рабочий трекер проекта — [GitHub Issues репозитория berezzka/Scanner_esp32s3](https://github.com/berezzka/Scanner_esp32s3/issues). Ветка с документацией проекта — `wayfinder/scanner`. Файлы в `.scratch/scanner/` сохранены как архив до переноса. Новые задачи, статусы, зависимости и ответы веди в GitHub.

Репозиторий публичный. Используй псевдонимы ООО «ПИТ» и «ИС». Не публикуй персональные данные, адреса инфраструктуры, токены, пароли, серийные номера, исходные производственные этикетки и необработанные снимки оборудования.

## Conventions

Используй GitHub CLI (`gh`) из корня проекта. На Windows переносимая установка может находиться в `%LOCALAPPDATA%\Programs\GitHub CLI\bin\gh.exe`. Если её нет в PATH, добавь этот каталог в PATH текущего процесса. Перед изменениями проверь подключённый аккаунт и репозиторий. Подойдёт действующий вход GitHub CLI или авторизованный Git Credential Manager для github.com в текущем процессе. Не выводи данные входа и не записывай их в проект.

```powershell
gh repo view --json 'nameWithOwner,hasIssuesEnabled,viewerPermission'
gh issue list --state open --json 'number,title,labels,assignees,url'
gh issue view $number --json 'number,title,state,labels,body,comments,assignees,url'
```

Для обычных задач используй [стандартные метки](triage-labels.md). Описание удобно передавать через `--body-file` в UTF-8. При повторном запуске сначала проверь существующие задачи, чтобы не создавать дубли.

## PRs as a request surface

<!-- PRs as a request surface: no -->

Внешние запросы на изменение кода не входят в очередь первичного разбора задач.

## Wayfinding operations

Главная задача — [Wi-Fi-сканеры для швейного производства](https://github.com/berezzka/Scanner_esp32s3/issues/1). У неё метка `wayfinder:map`. Открытые вопросы видны в **Sub-issues**. На каждый вопрос приходится одна метка типа — `wayfinder:task`, `wayfinder:research`, `wayfinder:grilling` или `wayfinder:prototype`. Не добавляй к ним метки обычных задач.

### Начало сессии

Прочитай карту и её заметки. В начале работы сообщи пользователю этап, число закрытых, доступных и заблокированных вопросов, название текущего вопроса и ожидаемый результат. Ссылайся на задачи по названиям. Если пользователь не указал конкретный вопрос, выбери первый доступный по порядку карты.

```powershell
$map = 1
gh issue view $map --json 'title,body,url'
$children = gh api --paginate --slurp "repos/{owner}/{repo}/issues/$map/sub_issues?per_page=100" | ConvertFrom-Json
$available = foreach ($page in $children) {
    foreach ($item in $page) {
        if ($item.state -eq 'open' -and @($item.assignees).Count -eq 0 -and $item.issue_dependencies_summary.blocked_by -eq 0) {
            $item
        }
    }
}
$available | Select-Object title,html_url
```

Перед началом работы перечитай исполнителей и блокировки выбранной задачи. Займи свободный вопрос командой `gh issue edit $number --add-assignee '@me'`. Если другой исполнитель уже занял вопрос, выбери следующий доступный.

Чтобы увидеть только незакрытые причины блокировки, используй команду `gh issue view $number --json blockedBy --jq '.blockedBy.nodes[] | select(.state == "OPEN") | .title'`.

### Новые вопросы и зависимости

Сначала создай дочернюю задачу с вопросом и меткой типа. Затем свяжи её с существующими вопросами через встроенную зависимость **Blocked by**. В примере `$number` обозначает зависимый вопрос, `$blocker` — вопрос, ответ на который нужен раньше.

```powershell
gh issue create --parent $map --title $title --body-file $questionFile --label $typeLabel
gh issue edit $number --add-blocked-by $blocker
gh api "repos/{owner}/{repo}/issues/$number/dependencies/blocked_by?per_page=100" --paginate
```

Для уже существующего вопроса привязка к карте выполняется командой `gh issue edit $map --add-sub-issue $number`. Если версия CLI не поддерживает эти флаги, используй `gh api` с методами GitHub REST для дочерних задач и зависимостей. В полях `sub_issue_id` и `issue_id` нужен числовой идентификатор базы GitHub, который возвращает `gh api "repos/{owner}/{repo}/issues/$number" --jq .id`.

### Завершение

1. Опубликуй ответ комментарием через `gh issue comment $number --body-file $answerFile`. Приложи ссылки на материалы. Закрой вопрос через `gh issue close $number --reason completed`.
2. Заново прочитай карту, сохрани правки других участников и добавь в **Decisions so far** ссылку с названием вопроса и кратким выводом. Полный ответ остаётся в комментарии. Для исключённого из объёма проекта вопроса укажи причину в **Out of scope**.
3. Если уточнился новый вопрос, создай карточку, добавь зависимости и убери соответствующий пункт из **Not yet specified**. Когда доступные вопросы закончились, проверь оставшиеся неопределённости.
4. Обнови карту командой `gh issue edit $map --body-file $mapFile`. Перечитай результаты и сообщи пользователю, какие решения приняты и что можно делать дальше.
