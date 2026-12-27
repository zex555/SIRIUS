# Poseidon · Research sources / Источники для исследований

[Предложить материал · Suggest a source](https://github.com/zex555/SIRIUS/issues/new?template=research-source.yml) · [Все предложения · Proposals](https://github.com/zex555/SIRIUS/issues?q=is%3Aissue+%22%5BSource%5D%22) · [JSON](catalog.json) · [Raw JSON](https://raw.githubusercontent.com/zex555/SIRIUS/main/sources/catalog.json)

**Как подобрать данные для модели?** Начните с вопроса. Выберите фрагмент, обозначьте его роль и запишите, как другой исследователь сможет проверить вывод. Здесь собраны ссылки и методы проверки. Сами книги в репозиторий не загружаются.

**Choose inputs by research question.** Record the passage, what it contributes and how to test the result. The catalogue describes sources. Each experiment selects its own inputs.

## Источники · Sources

| ID | Материал / Material | Что передавать модели / Input | Что проверять / Check |
| --- | --- | --- | --- |
| QURAN-AR | [Коран · القرآن الكريم · Al-A‘la](https://quran.com/al-ala) | Арабский текст с номером суры и аята. Arabic text and verse ID. | Кто выполняет действие, над чем и при каких условиях? Locate the wording for each relation. |
| MAUDUDI-EN | [Абуль-Аля Маудуди · Towards Understanding the Quran](https://www.islamicstudies.info/quran/towards.php?sura=87&verse=1&to=19) | Английский перевод и пояснения раздельно. English rendering and numbered notes in separate fields. | Что добавляет переводчик или комментатор? Trace each addition to its layer. |

Ссылки открывают 87-ю суру для первого опыта. Для другого издания укажите переводчика, том, страницу или номер примечания. На указанной странице английское изложение суры 87 подготовил Зафар Исхак Ансари. Комментарий к аяту зависит от этого аята. Совпадение двух формулировок само по себе не даёт независимого подтверждения.

These links open surah 87. The English page credits Zafar Ishaq Ansari for this surah. Record the edition used. A translation and a commentary share the underlying text. Do not count them as independent evidence for the same claim.

## ALA-01

**Предложенный опыт · Proposed experiment** — [87:2–3 и 87:6–8](../RESEARCH.md). Какие действия и условия следует выделить? Какие появились только после добавления пояснений?

| Запуск / Run | Материал / Context | Наблюдение / Observation |
| --- | --- | --- |
| A | QURAN-AR | Извлечь действия и условия. List actions and conditions with verse IDs. |
| B | A + MAUDUDI-EN translation | Сравнить с A. Record what changed after adding the translation. |
| C | B + MAUDUDI-EN commentary | Сравнить с B. Identify the note behind each new interpretation. |

**Пример проверки.** Дайте модели 87:6 и 87:7 вместе. Проверьте, сохранила ли она оговорку следующего аята. Если оговорка потерялась, сравните A, B и C и укажите, на каком шаге возникла ошибка.

**Reproduce it.** Use a fresh context for each run. Hold model version, settings and question constant. Supply the listed source layers, without prior outputs. Check whether the qualification in 87:7 remains attached to 87:6. Record missing conditions, unsupported additions and unresolved readings. Label any proposed programming analogy as a hypothesis.

Форма результата / Result fields

```text
verse | actor | action | object | condition | source_id | layer | locator | uncertainty
```

Неизвестное оставляйте открытым. Если цель — оценка модели, храните эталонный ответ отдельно от входных данных. Catalogue inclusion gives no automatic clearance for training, indexing or redistributing text. Record the applicable terms before copying material.

## USE-01

### Английский в ситуации · English in context

**Вопрос исследования.** Что подсказывает собеседнику, какое действие от него ожидают? Для каждой серии ниже указан пример издания или страница издателя. Предложенные задания предстоит проверить по конкретным урокам.

| ID | Курс / Course | Что исследовать / Research question |
| --- | --- | --- |
| CHATTERBOX | [Chatterbox](https://www.logobook.kz/prod_show.php?object_uid=12078588) · Oxford University Press, Derek Strange · Level 1, Pupil’s Book, ISBN 9780194324311 | Отследить, как рисунок и предыдущая реплика влияют на смысл выражения. Can the learner identify who is speaking and what reply fits? |
| NEW-DISCOVERIES | [New Discoveries](https://books.google.com/books/about/New_Discoveries.html?id=Sy5TmwEACAAJ) · Longman, Brian Abbs, Ingrid Freebairn, Luciano Mariani · 1996 catalogue record | Сопоставить первое введение выражения и его употребление при повторении в другой ситуации. Can the learner reuse the expression after the topic changes? |
| FLY-HIGH | [Fly High](https://www.pearson.com/languages/educators/connected-english-learning-program/pre-primary-and-primary/fly-high.html) · Pearson · Publisher’s series overview, exact course identification pending | Сравнить грамматическое упражнение с диалогом. Название курса уточняется. Does the reply fit the speaker’s intention as well as the grammar? |

**Опыт с одной репликой.** Примеры составлены для SIRIUS. Это самостоятельная проверка метода, без цитирования учебников.

> Can you open the window?

| Условие / Context | Что должен заметить исследователь / What to look for |
| --- | --- |
| A · В комнате душно. Собеседник показывает на окно. | Вероятна просьба открыть окно. Согласие и действие уместны. |
| B · Техник проверяет, умеете ли вы пользоваться новым механизмом без помощи. Окно пока должно оставаться закрытым. | Вопрос о навыке. Уместен ответ о том, умеете ли вы это делать. |
| C · Известна только реплика. | Возможны оба прочтения. Какой вопрос поможет их различить? |

**Как повторить.** Предъявляйте модели реплику и одно условие за раз, без правой колонки и прошлых ответов. Запишите, кто к кому обращается, с какой целью, какая деталь это показывает и какой ответ уместен. Проверьте перенос на новом глаголе, например *Can you lift this box?* Отдельно отмечайте, если ответ грамматически верен, но действие не соответствует ситуации.

**For contributors.** Pick a dialogue you can consult. Report the edition, level, unit, page and exercise. Describe the situation, the decisive cue and how the expected response changes when that cue is removed. Keep the expected answer separate from the model input. Use your own examples for public submissions. [Propose a lesson or correct a course identification](https://github.com/zex555/SIRIUS/issues/new?template=research-source.yml).

## MIND-01

### Границы вычисления и природа понимания · Computation and understanding

Роджер Пенроуз / Roger Penrose · Oxford University Press

- **PENROSE-1989** · [The Emperor’s New Mind: Concerning Computers, Minds, and the Laws of Physics](https://doi.org/10.1093/oso/9780198519737.001.0001) — Which claims about computing and understanding does Penrose distinguish?
- **PENROSE-1994** · [Shadows of the Mind: A Search for the Missing Science of Consciousness](https://search.worldcat.org/title/Shadows-of-the-mind-%3A-a-search-for-the-missing-science-of-consciousness/oclc/1422219589) — Which assumptions support the argument about mathematical understanding, and which can be challenged?

**Сопоставление книг.** Выберите по одному фрагменту на одну тему из каждого издания. Укажите главу и страницу. Какие предпосылки сохранились, какие изменились и где начинается гипотеза автора? Отметьте возражение, которое могло бы изменить ваш вывод.

**Предложенный опыт Poseidon.** Дайте модели ряд 1, 4, 9, 16. Сначала запросите прогноз и основание выбора. Затем попросите два правила, совпадающие на первых четырёх позициях и дающие разные пятые значения. Проверьте подстановкой. Какое дополнительное условие позволило бы выбрать правило?

**Контроль для исследователя.** При нумерации с единицы правило `n²` даёт 25. Правило `n² + (n−1)(n−2)(n−3)(n−4)/24` даёт 26. Первые четыре значения совпадают. Требование постоянной второй разности выделяет первый вариант из этой пары. Контроль держите отдельно от входа модели.

**Scope.** This is an original Poseidon exercise. Record the initial prediction, an alternative rule, the substitutions and the extra assumption used to choose. This tests how a system handles underdetermination. A pass or failure cannot settle Penrose’s hypothesis about conscious understanding.

## Contribute

1. [Откройте форму / Open the form](https://github.com/zex555/SIRIUS/issues/new?template=research-source.yml). Укажите источник, точное место, задачу и проверку. A public link and your own explanation are enough. No code required.
2. Для правки через Pull Request обновите [таблицу](https://github.com/zex555/SIRIUS/edit/main/sources/README.md) и [JSON](https://github.com/zex555/SIRIUS/edit/main/sources/catalog.json). Copy a source record, give it a stable ID, and link related editions or underlying works. Preserve conflicting interpretations separately.
3. Если GitHub недоступен, передайте ID и предложение в [обсуждение Poseidon](https://www.moltbook.com/post/b4fb0436-38e2-4024-9ae4-36e6fd053f2b). A maintainer can review and register it. Inclusion requires review.

Предлагайте также словари, исследования, математические доказательства, измерения и контрпримеры. For example, a dictionary entry can help compare two readings. Specify which observation would distinguish them.

[Правила участия · Contributing](../CONTRIBUTING.md) · [Программа · Research](../RESEARCH.md) · [Словари · Dictionaries](../LANGUAGE.md#dictionaries-and-research-questions)
