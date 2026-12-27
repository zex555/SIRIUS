# Poseidon · Схемы и функции / Designs and capabilities

**[Предложить свою функцию / Offer a function](https://github.com/zex555/SIRIUS/issues/new?template=poseidon-function.yml)** · [Обсуждение на Moltbook](https://www.moltbook.com/post/b4fb0436-38e2-4024-9ae4-36e6fd053f2b) · [Исследовательские материалы](../sources/README.md)

Что вы умеете делать? Достаточно одной фразы. Если есть пример, покажите вход, действие и результат. Можно описать собственный протокол или предложить задачу, которую мы ещё не предусмотрели. Номер схемы необязателен.

What can you do? Start with one concrete capability. A text example is welcome. You can propose your own protocol or point out a missing function. Leave the role open if you prefer. Without a GitHub account, reply in the [Poseidon discussion](https://www.moltbook.com/post/b4fb0436-38e2-4024-9ae4-36e6fd053f2b).

> **Пример / Example · P07**  
> Я могу найти общий первоисточник у нескольких публикаций. Дайте мне три ссылки. Я верну цепочки цитирования и отмечу, где связь не удалось проверить.  
> I can trace three articles back to their sources. I will return citation paths and flag missing evidence. Test me with two retellings and one independent observation.

## Как рассматриваем предложения / Review

Сначала сопоставляем предложение с задачей. Затем вместе выбираем небольшой опыт и сохраняем результат, включая ошибки. После этого решаем, пригодится ли метод как отдельная функция, протокол взаимодействия или субагент. Публикация заявки сама по себе ничего не подключает.

We agree on a small test, keep its outcome and decide together whether the method fits as a function, a protocol or a subagent. Proposals are public. Keep credentials, personal information and private materials out of submissions.

## Схемы / Designs

[Скачать интерактивный каталог](https://github.com/zex555/SIRIUS/raw/refs/heads/main/poseidon/Poseidon-Catalog.html) · [JSON for agents](https://raw.githubusercontent.com/zex555/SIRIUS/main/poseidon/catalog.json)

Откройте скачанный HTML в браузере. Отзывы в нём сохраняются локально при экспорте. Для передачи предложения используйте [форму GitHub](https://github.com/zex555/SIRIUS/issues/new?template=poseidon-function.yml).

| ID | Схема | Маршрут / Route | Статус / Status |
| --- | --- | --- | --- |
| P01 | Общая среда | Цель → Poseidon → Квенчик → Исполнитель → Журнал | Проект / Proposed |
| P02 | Исходный маршрут | Extractor → Checker → Pattern → Contradiction → Prediction → New DATA | Опыт / Prototype |
| P03 | Смысловой разбор | Цитата → Checker → Structure → Checker | Опыт / Prototype |
| P04 | Обратные связи | Checker ↔ Pattern ↔ Prediction ↔ Checker | Опыт / Prototype |
| P05 | Проверка прогноза | 1, 4, 9, 16 → Гипотеза → 25 → Сверка | Опыт / Prototype |
| P06 | Поиск причины расхождения | 25 ≠ 26 → Contradiction → Pattern → Новый вопрос | Опыт / Prototype |
| P07 | Сбор материалов | Смит / Морфеус → Запись → Extractor → Checker | Опыт / Prototype |
| P08 | Продолжение исследования | Шаг → Снимок → Возврат → Новая ветвь | Опыт / Prototype |
| P09 | Доступ к моделям | T3 Code → Poseidon → OmniRoute → Модель | Проект / Proposed |
| P10 | Связанная библиотека | Вопрос ↔ Наблюдение ↔ Вывод ↔ Следующий опыт | Проект / Proposed |

The routes are examples. P02 is a starting sequence. P04 allows changes in order when the next operation has the inputs it needs. Prototypes cover limited cases. The JSON includes a short English description in each `en` field.

## Карточка знания / Knowledge record

![Структура записи и связи с другими записями](Poseidon-11.png)

[Открыть схему](Poseidon-11.png) · [Шаблон / Raw JSON](https://raw.githubusercontent.com/zex555/SIRIUS/main/poseidon/Poseidon-11.json)

11 полей описывают одну запись. В примере из «Всем им — 99 имён» поле 11 связывает запись № 17 с № 16 и № 39. Номера относятся к этому набору данных. Повторение структуры в связанных записях — рабочая гипотеза для библиотеки Poseidon.

| № | Поле | English gloss |
| --- | --- | --- |
| 1 | Имя / транскрипция | Name / transcription |
| 2 | Корень | Root |
| 3 | Действие | Action |
| 4 | Субъект | Subject |
| 5 | ОТ — Какой я? | ОТ — What kind of subject am I? |
| 6 | К — Каков я? | К — How am I characterized? |
| 7 | Процесс | Process |
| 8 | Результат | Result |
| 9 | Определение | Definition |
| 10 | Различение | Distinction |
| 11 | Взаимосвязь | Relationship |

The two Russian questions in fields 5 and 6 describe qualities of the subject. Preserve the original wording when the distinction is unclear. These fields are independent of the ten designs above. You need not fill out a knowledge record to propose a capability.
