# Евик · GitHowTo

Практика по [курсу GitHowTo](https://githowto.com/ru). В проекте есть страница [index.html](index.html), таблица стилей и история работы с несколькими репозиториями. Команды выполнены в изолированных каталогах с помощью автоматизированного сценария 29 декабря 2026 года. Время операций сохранено в истории Git.

## Как проверить результат

- [Команды и вывод Git](evidence/Evik_GitHowTo.txt) показывают все этапы, включая отмену правок, прерванное слияние и сетевое клонирование.
- Ветка **lessons** хранит результат практики без файлов публикации. В **style** виден результат перебазирования. Ветка **demo/merge** сохраняет вариант со слиянием. Их деревья файлов совпадают, а истории различаются.
- **demo/staging** показывает разделение трёх файлов на два коммита. **demo/revert** и **demo/before-amend** сохраняют операции, которые исчезли из основной ветки после reset и amend.
- Метки **v1-beta** и **v1** относятся к первым версиям страницы. Метка **evik-course** отмечает общую версию из work и home. В последнем коммите практики исправлен путь к стилям после переноса файла в каталог css.

## Проверка после клонирования

```sh
git log --graph --oneline --all --decorate
git diff --exit-code origin/demo/merge origin/style
git log --follow origin/lessons -- css/style.css
git show v1:hello.html
git bundle verify evidence/Evik.bundle
```

Команда сравнения веток завершается с кодом 0. В [архиве Git](evidence/Evik.bundle) находятся исходные объекты, ветки и теги упражнений. Его можно клонировать отдельно командой `git clone -b main evidence/Evik.bundle evik-practice`.

## Указатель по журналу

| Этап | Результат |
| --- | --- |
| [00](evidence/Evik_GitHowTo.txt#L3) | Подготовка материалов |
| [01](evidence/Evik_GitHowTo.txt#L8) | Параметры Git в отдельном профиле для практики |
| [02](evidence/Evik_GitHowTo.txt#L24) | Создание проекта |
| [03](evidence/Evik_GitHowTo.txt#L38) | Проверка состояния |
| [04](evidence/Evik_GitHowTo.txt#L44) | Изменение страницы |
| [05](evidence/Evik_GitHowTo.txt#L64) | Добавление в индекс |
| [06](evidence/Evik_GitHowTo.txt#L73) | Отделение связанных правок от независимой |
| [07](evidence/Evik_GitHowTo.txt#L110) | Фиксация заголовка |
| [08](evidence/Evik_GitHowTo.txt#L129) | Два состояния одного файла |
| [09](evidence/Evik_GitHowTo.txt#L193) | История, фильтры и формат вывода |
| [10](evidence/Evik_GitHowTo.txt#L256) | Сравнение первого состояния и вершины main |
| [11](evidence/Evik_GitHowTo.txt#L296) | Метки версий |
| [12](evidence/Evik_GitHowTo.txt#L345) | Отмена изменения рабочего файла |
| [13](evidence/Evik_GitHowTo.txt#L372) | Отмена изменений в индексе и рабочем каталоге |
| [14](evidence/Evik_GitHowTo.txt#L389) | Обратный коммит |
| [15](evidence/Evik_GitHowTo.txt#L413) | Возврат к v1 с временной меткой |
| [16](evidence/Evik_GitHowTo.txt#L438) | Удаление временной метки |
| [17](evidence/Evik_GitHowTo.txt#L452) | Дополнение предыдущего коммита |
| [18](evidence/Evik_GitHowTo.txt#L482) | Работа над оформлением в ветке style |
| [19](evidence/Evik_GitHowTo.txt#L505) | Сравнение версий в двух ветках |
| [20](evidence/Evik_GitHowTo.txt#L539) | Переименование и перенос с сохранением истории |
| [21](evidence/Evik_GitHowTo.txt#L604) | Отдельное изменение в main |
| [22](evidence/Evik_GitHowTo.txt#L617) | Расхождение веток |
| [23](evidence/Evik_GitHowTo.txt#L631) | Объединение веток |
| [24](evidence/Evik_GitHowTo.txt#L654) | Конкурирующие изменения заголовка |
| [25](evidence/Evik_GitHowTo.txt#L683) | Конфликт при слиянии, отмена и разрешение |
| [26](evidence/Evik_GitHowTo.txt#L783) | Изучение графа после merge |
| [27](evidence/Evik_GitHowTo.txt#L789) | Возврат style к состоянию до двух слияний |
| [28](evidence/Evik_GitHowTo.txt#L823) | Перенос коммитов style поверх main |
| [29](evidence/Evik_GitHowTo.txt#L898) | Перемотка main к результату style |
| [30](evidence/Evik_GitHowTo.txt#L927) | Второй рабочий каталог |
| [31](evidence/Evik_GitHowTo.txt#L943) | Проверка клона |
| [32](evidence/Evik_GitHowTo.txt#L962) | Проверка источника origin |
| [33](evidence/Evik_GitHowTo.txt#L979) | Локальные и удалённые ветки |
| [34](evidence/Evik_GitHowTo.txt#L989) | Правка README в первом репозитории |
| [35](evidence/Evik_GitHowTo.txt#L1000) | Получение объектов без обновления рабочих файлов |
| [36](evidence/Evik_GitHowTo.txt#L1027) | Применение изменений из origin/main |
| [37](evidence/Evik_GitHowTo.txt#L1040) | Отслеживание удалённой ветки style |
| [38](evidence/Evik_GitHowTo.txt#L1057) | Общий репозиторий без рабочего дерева |
| [39](evidence/Evik_GitHowTo.txt#L1075) | Второй удалённый репозиторий |
| [40](evidence/Evik_GitHowTo.txt#L1091) | Публикация изменений в общем репозитории |
| [41](evidence/Evik_GitHowTo.txt#L1106) | Получение общей версии в home |
| [42](evidence/Evik_GitHowTo.txt#L1127) | Локальный Git-сервер и сетевой клон |
