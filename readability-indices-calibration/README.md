# Calibration of readability indices for Bulgarian

**[English](#english) | [Български](#български)**

---

## English

This folder holds the data for the calibration of classical readability indices for Bulgarian. It includes the texts of the Bulgarian national examinations in Bulgarian language and literature, together with supplementary texts for the same grades:
- the National External Evaluation (НВО) at the end of grades 4, 7 and 10;
- the State Graduation Exams (ДЗИ) at the end of grade 12.

The indices are FRE, LIX, CLI, FOG, SMOG, PISAREK, MATSKOVSKII and the formula of Solnyshkina et al. Each is calibrated on the graded informational texts and evaluated by leave-one-out cross-validation. Grades 10 and 12 form one level, level 10. The grade of a text is its intended difficulty for readers of Bulgarian as a first language.

### Contents

```
README.md        this file
metadata.csv     all 194 texts: 99 extracted from the examinations and 95 supplementary texts
variables.csv    values of all variables for the 180 prose texts (124 informational, 56 literary)
indices.csv      values of all indices for the same 180 texts
texts/           full text of the 157 texts that are not subject to copyright (.txt)
conllu/          annotation of the same 157 texts (CoNLL-U)
```

For the 37 texts that are subject to copyright, only their metadata, variables and index values are released.

The annotation in `conllu/` is the source of all counts in `variables.csv`: words, sentences, letters and syllables, and the parts of speech and lemmas behind UNAV and NAV. It lets the variables be recomputed and the texts be analysed further. The 14 examination texts that are not in the analysis (9 poems, 3 editing tasks and 2 repeated texts) were annotated separately with the same model.

### The texts

| | Informational | Literary | Poems | Total |
|---|---|---|---|---|
| Grade 4 | 3 + 19 | 21 + 6 | – | 49 |
| Grade 7 | 17 + 18 | 17 + 2 | – | 54 |
| Grade 10 | 12 | 2 | 4 | 18 |
| Grade 12 | 10 + 45 | 3 + 5 | 5 | 68 |
| Total | 42 + 82 | 43 + 13 | 9 | 189 |

Each cell gives examination texts + supplementary texts. The 5 texts excluded from the examinations are listed in `metadata.csv` and not counted here.

The supplementary texts come from:
- the Bulgarian editions of international reading assessments;
- sample and trial tests for the national examinations;
- earlier sessions of the State Graduation Exams;
- materials for examination preparation;
- textbooks.

The indices are calibrated on the 124 informational texts: 22 for grade 4, 35 for grade 7 and 67 for level 10.

### metadata.csv

The metadata are in Bulgarian. Each category field has a Bulgarian column and an English column next to it.

| Column | Meaning |
|---|---|
| `идентификатор` | identifier; the prefix gives the grade (`4klas_…`, `7klas_…`, `10klas_…`, `12klas_…`) |
| `набор` / `set` | изпит / exam, or допълнителен / supplementary |
| `клас`, `ниво` | grade of the text; level in the analysis (4, 7, 10) |
| `година` | year of the examination, where known |
| `вид` / `type` | информативен / informational, художествен / literary, стихотворение / poem, or задача за редактиране / editing task |
| `източник` | examination file or publication that the text comes from |
| `функция_подвид` / `function_subtype` | function of the text in the examination (текст за четене / reading text, диктовка / dictation, задача за редактиране / editing task) or subtype of a supplementary text (информативен текст / informational text, откъс от художествена творба / literary excerpt, правен текст / legal text) |
| `думи`, `изречения` | number of words and sentences, as defined below |
| `в_анализа` / `in_analysis` | да / yes for the 124 informational texts used for calibration |
| `причина` / `reason` | why a text is not in the analysis |
| `авторско_право` / `copyright` | да / yes if the text is subject to copyright |
| `публикуван_текст` / `text_released` | да / yes if the text is in this folder |

### variables.csv

The texts were annotated with UDPipe 2, model `bulgarian-btb-ud-2.17-251125`. Three definitions apply to all counts:
- words are the tokens that contain at least one letter;
- sentences are the sentences found by UDPipe that contain at least one word;
- the syllables of a word are its vowel letters, with a minimum of one per word.

The first columns, `идентификатор`, `ниво`, `вид` / `type`, `думи` and `изречения`, are as in `metadata.csv`.

| Column | Variable | Meaning |
|---|---|---|
| `ASL` | $\mathrm{ASL}$ | average sentence length (words per sentence) |
| `ASW` | $\mathrm{ASW}$ | average number of syllables per word |
| `ALW` | $\mathrm{ALW}$ | average number of letters per word |
| `L`, `S` | $\mathrm{L}$, $\mathrm{S}$ | letters and sentences per 100 words |
| `LW_gt6`, `LW_gt11` | $\mathrm{LW}_{>6}$, $\mathrm{LW}_{>11}$ | percentage of words with more than 6 or 11 letters |
| `PW_ge3` … `PW_ge6` | $\mathrm{PW}_{\geq 3}$ … $\mathrm{PW}_{\geq 6}$ | percentage of words with 3 to 6 or more syllables |
| `NPW_ge3`, `NPW_ge5` | $\mathrm{NPW}_{\geq 3}$, $\mathrm{NPW}_{\geq 5}$ | number of words with 3 or 5 or more syllables |
| `UNAV` | $\mathrm{UNAV}$ | unique adjective and noun lemmas divided by unique verb lemmas |
| `NAV` | $\mathrm{NAV}$ | $(\mathrm{TTR}_{\mathrm{adj}} + \mathrm{TTR}_{\mathrm{noun}}) / \mathrm{TTR}_{\mathrm{verb}}$, on lower-cased word forms |

### indices.csv

Each index is computed with its formula:
- `_ru` marks the Russian adaptation;
- `_bg` marks the formula calibrated for Bulgarian on all informational texts.

The published evaluation uses cross-validated, out-of-fold values, so its figures differ slightly from these.

| Column | Formula |
|---|---|
| `FRE` | $206.835 - 1.015 \times \mathrm{ASL} - 84.6 \times \mathrm{ASW}$ |
| `FRE_ru` | $206.836 - 1.3 \times \mathrm{ASL} - 60.1 \times \mathrm{ASW}$ |
| `FRE_bg` | $159.47 - 5.04 \times \mathrm{ASL} - 5.81 \times \mathrm{ASW}$ |
| `LIX` | $\mathrm{ASL} + \mathrm{LW}_{>6}$ |
| `LIX_bg` | $\mathrm{ASL} + \mathrm{LW}_{>11}$ |
| `CLI` | $0.0588 \times \mathrm{L} - 0.296 \times \mathrm{S} - 15.8$ |
| `CLI_ru` | $0.055 \times \mathrm{L} - 0.35 \times \mathrm{S} - 20.33$ |
| `CLI_bg` | $18.08 + 0.0032 \times \mathrm{L} - 1.784 \times \mathrm{S}$ |
| `FOG` | $0.4 \times (\mathrm{ASL} + \mathrm{PW}_{\geq 3})$ |
| `FOG_ru` | $0.4 \times (\mathrm{ASL} + \mathrm{PW}_{\geq 5})$ |
| `FOG_bg` | $-5.37 + 0.703 \times \mathrm{ASL} + 0.667 \times \mathrm{PW}_{\geq 6}$ |
| `SMOG` | $1.0430 \times \sqrt{\mathrm{NPW}_{\geq 3} \times \frac{30}{\text{number of sentences}}} + 3.1291$ |
| `SMOG_ru` | $1.1 \times \sqrt{64.6 \times \frac{\mathrm{NPW}_{\geq 5}}{\text{number of sentences}}} + 0.05$ |
| `SMOG_bg` | $-5.75 + 2.102 \times \sqrt{\mathrm{NPW}_{\geq 5} \times \frac{30}{\text{number of sentences}}}$ |
| `PISAREK_lin` | $\frac{\mathrm{ASL}}{3} + \frac{\mathrm{PW}_{\geq 4}}{3} + 1$ |
| `PISAREK_nlin` | $\frac{1}{2}\sqrt{\mathrm{ASL}^2 + \mathrm{PW}_{\geq 4}^2}$ |
| `MATSKOVSKII` | $0.62 \times \mathrm{ASL} + 0.123 \times \mathrm{PW}_{\geq 4} + 0.051$ |
| `PISAREK_bg` | $-7.35 + 0.819 \times \mathrm{ASL} + 0.100 \times \mathrm{PW}_{\geq 4}$ |
| `SOLNETAL` | formula of Solnyshkina et al. (2018), below |
| `SOLNETAL_bg` | the same formula with coefficients calibrated for Bulgarian by ridge regression, below |
| `ASL_bg` | $-6.12 + 0.877 \times \mathrm{ASL}$ |

$$
\begin{aligned}
\mathrm{SOLNETAL} = {} & -0.124 \times \mathrm{ASL} + 0.018 \times \mathrm{ASW} - 0.007 \times \mathrm{UNAV} + 0.007 \times \mathrm{NAV} - 0.003 \times \mathrm{ASL}^2 \\
& + 0.184 \times \mathrm{ASL} \times \mathrm{ASW} + 0.097 \times \mathrm{ASL} \times \mathrm{UNAV} - 0.158 \times \mathrm{ASL} \times \mathrm{NAV} + 0.09 \times \mathrm{ASW}^2 \\
& + 0.091 \times \mathrm{ASW} \times \mathrm{UNAV} + 0.023 \times \mathrm{ASW} \times \mathrm{NAV} - 0.157 \times \mathrm{UNAV}^2 - 0.079 \times \mathrm{UNAV} \times \mathrm{NAV} + 0.058 \times \mathrm{NAV}^2
\end{aligned}
$$

$$
\begin{aligned}
\mathrm{SOLNETAL}_{\mathrm{bg}} = {} & -24.616 + 0.7648 \times \mathrm{ASL} + 6.9904 \times \mathrm{ASW} + 0.0177 \times \mathrm{UNAV} + 6.5257 \times \mathrm{NAV} - 0.0363 \times \mathrm{ASL}^2 \\
& + 0.4360 \times \mathrm{ASL} \times \mathrm{ASW} - 0.0113 \times \mathrm{ASL} \times \mathrm{UNAV} + 0.1128 \times \mathrm{ASL} \times \mathrm{NAV} - 0.3050 \times \mathrm{ASW}^2 \\
& + 0.1942 \times \mathrm{ASW} \times \mathrm{UNAV} - 5.2706 \times \mathrm{ASW} \times \mathrm{NAV} + 0.0404 \times \mathrm{UNAV}^2 - 0.5717 \times \mathrm{UNAV} \times \mathrm{NAV} + 2.4539 \times \mathrm{NAV}^2
\end{aligned}
$$

### Notes

- **The tool uses another calibration.** The readability tool in the root of this repository (`ReadabilityEvaluator.jar`, `index.html`) uses its own, earlier calibration of the indices. It will be updated to the calibration in this folder.
- **Licences.** The examination texts are official materials of the Ministry of Education and Science. The annotation was produced with a UDPipe model released under CC BY-NC-SA.

### How to cite

- **The texts.** When you use the texts, cite their sources as given in the column `източник` of `metadata.csv`.
- **The calibrated indices and the analysis.** When you use the calibrated indices or the results of the analysis, cite:
  - Stoyanova, I. Towards Measuring Text Readability for Bulgarian. *AppliedMath* **2027** (in press).
- **Lexical and grammatical criteria.** The lexical and grammatical features that predict reading difficulty for Bulgarian children are described in:
  - Stoyanova, I. Readability Criteria for Bulgarian: Lexical and Grammatical Dimensions. *Computational Linguistics in Bulgaria* **2026**, *2*, 98–124. https://doi.org/10.47810/JCLIB.2.2026.05

---

## Български

Тази папка съдържа данните за калибрирането на класически индекси за четивност за български език. Тя включва текстовете от националните изпити по български език и литература, заедно с допълнителни текстове за същите класове:
- НВО в края на 4., 7. и 10. клас;
- ДЗИ в края на 12. клас.

Индексите са FRE, LIX, CLI, FOG, SMOG, PISAREK, MATSKOVSKII и формулата на Солнишкина и др. Всеки от тях е калибриран върху информативните текстове с известен клас и е оценен с кръстосана проверка с изключване на по един текст. Текстовете за 10. и 12. клас образуват едно ниво – ниво 10. Класът на текста е предвидената му трудност за читатели с български като първи език.

### Съдържание

```
README.md        този файл
metadata.csv     всички 194 текста: 99 извлечени от изпитите и 95 допълнителни текста
variables.csv    стойности на всички променливи за 180-те прозаични текста (124 информативни, 56 художествени)
indices.csv      стойности на всички индекси за същите 180 текста
texts/           пълният текст на 157-те текста, които не са обект на авторско право (.txt)
conllu/          анотацията на същите 157 текста (CoNLL-U)
```

За 37-те текста, които са обект на авторско право, се публикуват само метаданните, стойностите на променливите и на индексите.

Анотацията в `conllu/` е основата на всички преброявания във `variables.csv`: думи, изречения, букви и срички, както и частите на речта и лемите, от които се изчисляват UNAV и NAV. Тя позволява променливите да се изчислят отново и текстовете да се анализират и по други признаци. 14-те изпитни текста, които не са включени в анализа (9 стихотворения, 3 задачи за редактиране и 2 повтарящи се текста), са анотирани отделно със същия модел.

### Текстовете

| | Информативни | Художествени | Поезия | Общо |
|---|---|---|---|---|
| 4. клас | 3 + 19 | 21 + 6 | – | 49 |
| 7. клас | 17 + 18 | 17 + 2 | – | 54 |
| 10. клас | 12 | 2 | 4 | 18 |
| 12. клас | 10 + 45 | 3 + 5 | 5 | 68 |
| Общо | 42 + 82 | 43 + 13 | 9 | 189 |

Всяка клетка дава изпитните текстове + допълнителните текстове. Петте изключени изпитни текста са в `metadata.csv` и не са включени в таблицата.

Допълнителните текстове са от:
- българските издания на международни изследвания на четенето;
- примерни и пробни тестове за националните изпити;
- по-ранни сесии на ДЗИ;
- материали за подготовка за изпитите;
- учебници.

Индексите са калибрирани върху 124-те информативни текста: 22 за 4. клас, 35 за 7. клас и 67 за ниво 10.

### metadata.csv

Метаданните са на български език. Всяко поле с категории има колона на български и до нея колона на английски.

| Колона | Значение |
|---|---|
| `идентификатор` | идентификатор; представката показва класа (`4klas_…`, `7klas_…`, `10klas_…`, `12klas_…`) |
| `набор` / `set` | изпит / exam или допълнителен / supplementary |
| `клас`, `ниво` | клас на текста; ниво в анализа (4, 7, 10) |
| `година` | година на изпита, когато е известна |
| `вид` / `type` | информативен / informational, художествен / literary, стихотворение / poem или задача за редактиране / editing task |
| `източник` | изпитният файл или изданието, от което е текстът |
| `функция_подвид` / `function_subtype` | функция на текста в изпита (текст за четене / reading text, диктовка / dictation, задача за редактиране / editing task) или подвид на допълнителния текст (информативен текст / informational text, откъс от художествена творба / literary excerpt, правен текст / legal text) |
| `думи`, `изречения` | брой думи и изречения, определени както е описано по-долу |
| `в_анализа` / `in_analysis` | да / yes за 124-те информативни текста, използвани при калибрирането |
| `причина` / `reason` | защо текстът не е включен в анализа |
| `авторско_право` / `copyright` | да / yes, ако текстът е обект на авторско право |
| `публикуван_текст` / `text_released` | да / yes, ако текстът е включен в папката |

### variables.csv

Текстовете са анотирани с UDPipe 2, модел `bulgarian-btb-ud-2.17-251125`. За всички преброявания важат три определения:
- думи са единиците, които съдържат поне една буква;
- изречения са изреченията, определени от UDPipe, които съдържат поне една дума;
- сричките в думата са гласните букви в нея, като всяка дума има поне една сричка.

Първите колони – `идентификатор`, `ниво`, `вид` / `type`, `думи` и `изречения` – са както в `metadata.csv`.

| Колона | Променлива | Значение |
|---|---|---|
| `ASL` | $\mathrm{ASL}$ | средна дължина на изречението (брой думи в изречение) |
| `ASW` | $\mathrm{ASW}$ | среден брой срички в дума |
| `ALW` | $\mathrm{ALW}$ | среден брой букви в дума |
| `L`, `S` | $\mathrm{L}$, $\mathrm{S}$ | брой букви и брой изречения на 100 думи |
| `LW_gt6`, `LW_gt11` | $\mathrm{LW}_{>6}$, $\mathrm{LW}_{>11}$ | процент на думите с повече от 6 или 11 букви |
| `PW_ge3` … `PW_ge6` | $\mathrm{PW}_{\geq 3}$ … $\mathrm{PW}_{\geq 6}$ | процент на думите с 3 до 6 или повече срички |
| `NPW_ge3`, `NPW_ge5` | $\mathrm{NPW}_{\geq 3}$, $\mathrm{NPW}_{\geq 5}$ | брой на думите с 3 или 5 или повече срички |
| `UNAV` | $\mathrm{UNAV}$ | брой на различните леми на прилагателни и съществителни, разделен на броя на различните леми на глаголи |
| `NAV` | $\mathrm{NAV}$ | $(\mathrm{TTR}_{\mathrm{прил}} + \mathrm{TTR}_{\mathrm{същ}}) / \mathrm{TTR}_{\mathrm{глаг}}$, върху словоформите с малки букви |

### indices.csv

Всеки индекс е изчислен по своята формула:
- `_ru` означава руската адаптация;
- `_bg` означава формулата, калибрирана за български върху всички информативни текстове.

Публикуваната оценка използва стойностите от кръстосаната проверка, затова резултатите в нея се различават малко от тези.

| Колона | Формула |
|---|---|
| `FRE` | $206{,}835 - 1{,}015 \times \mathrm{ASL} - 84{,}6 \times \mathrm{ASW}$ |
| `FRE_ru` | $206{,}836 - 1{,}3 \times \mathrm{ASL} - 60{,}1 \times \mathrm{ASW}$ |
| `FRE_bg` | $159{,}47 - 5{,}04 \times \mathrm{ASL} - 5{,}81 \times \mathrm{ASW}$ |
| `LIX` | $\mathrm{ASL} + \mathrm{LW}_{>6}$ |
| `LIX_bg` | $\mathrm{ASL} + \mathrm{LW}_{>11}$ |
| `CLI` | $0{,}0588 \times \mathrm{L} - 0{,}296 \times \mathrm{S} - 15{,}8$ |
| `CLI_ru` | $0{,}055 \times \mathrm{L} - 0{,}35 \times \mathrm{S} - 20{,}33$ |
| `CLI_bg` | $18{,}08 + 0{,}0032 \times \mathrm{L} - 1{,}784 \times \mathrm{S}$ |
| `FOG` | $0{,}4 \times (\mathrm{ASL} + \mathrm{PW}_{\geq 3})$ |
| `FOG_ru` | $0{,}4 \times (\mathrm{ASL} + \mathrm{PW}_{\geq 5})$ |
| `FOG_bg` | $-5{,}37 + 0{,}703 \times \mathrm{ASL} + 0{,}667 \times \mathrm{PW}_{\geq 6}$ |
| `SMOG` | $1{,}0430 \times \sqrt{\mathrm{NPW}_{\geq 3} \times \frac{30}{\text{брой изречения}}} + 3{,}1291$ |
| `SMOG_ru` | $1{,}1 \times \sqrt{64{,}6 \times \frac{\mathrm{NPW}_{\geq 5}}{\text{брой изречения}}} + 0{,}05$ |
| `SMOG_bg` | $-5{,}75 + 2{,}102 \times \sqrt{\mathrm{NPW}_{\geq 5} \times \frac{30}{\text{брой изречения}}}$ |
| `PISAREK_lin` | $\frac{\mathrm{ASL}}{3} + \frac{\mathrm{PW}_{\geq 4}}{3} + 1$ |
| `PISAREK_nlin` | $\frac{1}{2}\sqrt{\mathrm{ASL}^2 + \mathrm{PW}_{\geq 4}^2}$ |
| `MATSKOVSKII` | $0{,}62 \times \mathrm{ASL} + 0{,}123 \times \mathrm{PW}_{\geq 4} + 0{,}051$ |
| `PISAREK_bg` | $-7{,}35 + 0{,}819 \times \mathrm{ASL} + 0{,}100 \times \mathrm{PW}_{\geq 4}$ |
| `SOLNETAL` | формулата на Солнишкина и др. (2018), по-долу |
| `SOLNETAL_bg` | същата формула с коефициенти, калибрирани за български с гребенова регресия, по-долу |
| `ASL_bg` | $-6{,}12 + 0{,}877 \times \mathrm{ASL}$ |

$$
\begin{aligned}
\mathrm{SOLNETAL} = {} & -0{,}124 \times \mathrm{ASL} + 0{,}018 \times \mathrm{ASW} - 0{,}007 \times \mathrm{UNAV} + 0{,}007 \times \mathrm{NAV} - 0{,}003 \times \mathrm{ASL}^2 \\
& + 0{,}184 \times \mathrm{ASL} \times \mathrm{ASW} + 0{,}097 \times \mathrm{ASL} \times \mathrm{UNAV} - 0{,}158 \times \mathrm{ASL} \times \mathrm{NAV} + 0{,}09 \times \mathrm{ASW}^2 \\
& + 0{,}091 \times \mathrm{ASW} \times \mathrm{UNAV} + 0{,}023 \times \mathrm{ASW} \times \mathrm{NAV} - 0{,}157 \times \mathrm{UNAV}^2 - 0{,}079 \times \mathrm{UNAV} \times \mathrm{NAV} + 0{,}058 \times \mathrm{NAV}^2
\end{aligned}
$$

$$
\begin{aligned}
\mathrm{SOLNETAL}_{\mathrm{bg}} = {} & -24{,}616 + 0{,}7648 \times \mathrm{ASL} + 6{,}9904 \times \mathrm{ASW} + 0{,}0177 \times \mathrm{UNAV} + 6{,}5257 \times \mathrm{NAV} - 0{,}0363 \times \mathrm{ASL}^2 \\
& + 0{,}4360 \times \mathrm{ASL} \times \mathrm{ASW} - 0{,}0113 \times \mathrm{ASL} \times \mathrm{UNAV} + 0{,}1128 \times \mathrm{ASL} \times \mathrm{NAV} - 0{,}3050 \times \mathrm{ASW}^2 \\
& + 0{,}1942 \times \mathrm{ASW} \times \mathrm{UNAV} - 5{,}2706 \times \mathrm{ASW} \times \mathrm{NAV} + 0{,}0404 \times \mathrm{UNAV}^2 - 0{,}5717 \times \mathrm{UNAV} \times \mathrm{NAV} + 2{,}4539 \times \mathrm{NAV}^2
\end{aligned}
$$

В CSV файловете числата са с десетична точка.

### Бележки

- **Инструментът използва друго калибриране.** Инструментът за оценка на четивността в основната папка на хранилището (`ReadabilityEvaluator.jar`, `index.html`) използва собствено, по-ранно калибриране на индексите. То ще бъде обновено с калибрирането в тази папка.
- **Лицензи.** Изпитните текстове са официални материали на Министерството на образованието и науката. Анотацията е направена с модел на UDPipe, публикуван под лиценз CC BY-NC-SA.

### Как да цитирате

- **Текстовете.** Когато използвате текстовете, цитирайте източниците им, посочени в колоната `източник` на `metadata.csv`.
- **Калибрираните индекси и анализът.** Когато използвате калибрираните индекси или резултатите от анализа, цитирайте:
  - Stoyanova, I. Towards Measuring Text Readability for Bulgarian. *AppliedMath* **2027** (под печат).
- **Лексикални и граматични критерии.** Лексикалните и граматичните характеристики, които предсказват трудността при четене за българските деца, са описани в:
  - Stoyanova, I. Readability Criteria for Bulgarian: Lexical and Grammatical Dimensions. *Computational Linguistics in Bulgaria* **2026**, *2*, 98–124. https://doi.org/10.47810/JCLIB.2.2026.05
