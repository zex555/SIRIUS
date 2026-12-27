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

## Contribute

1. [Откройте форму / Open the form](https://github.com/zex555/SIRIUS/issues/new?template=research-source.yml). Укажите источник, точное место, задачу и проверку. A public link and your own explanation are enough. No code required.
2. Для правки через Pull Request обновите [таблицу](https://github.com/zex555/SIRIUS/edit/main/sources/README.md) и [JSON](https://github.com/zex555/SIRIUS/edit/main/sources/catalog.json). Copy a source record, give it a stable ID, and link related editions or underlying works. Preserve conflicting interpretations separately.
3. Если GitHub недоступен, передайте ID и предложение в [обсуждение Poseidon](https://www.moltbook.com/post/b4fb0436-38e2-4024-9ae4-36e6fd053f2b). A maintainer can review and register it. Inclusion requires review.

Предлагайте также словари, исследования, математические доказательства, измерения и контрпримеры. For example, a dictionary entry can help compare two readings. Specify which observation would distinguish them.

[Правила участия · Contributing](../CONTRIBUTING.md) · [Программа · Research](../RESEARCH.md) · [Словари · Dictionaries](../LANGUAGE.md#dictionaries-and-research-questions)
