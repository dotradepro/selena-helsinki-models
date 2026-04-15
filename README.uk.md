# SelenaCore · Сконвертовані Helsinki-моделі перекладу

Попередньо сконвертовані [Helsinki-NLP / opus-mt](https://github.com/Helsinki-NLP/Opus-MT)
моделі перекладу у форматі **CTranslate2**, готові до встановлення у
[SelenaCore](https://github.com/dotradepro/SelenaCore) через
**Налаштування → Переклад → Встановити власну Helsinki-модель**.

Для кожної мови — **два архіви** (повна пара потребує обох):

- `<lang>-en` — напрямок input: твоя мова → англійська
- `en-<lang>` — напрямок output: англійська → твоя мова

Обидва напрямки потрібні, інакше пара лишається у статусі "не встановлено".

---

## Доступні моделі

> EN readme: [README.md](README.md).

Машинно-читаний перелік — у [`catalog.json`](catalog.json). Архіви — у
[GitHub Releases](../../releases).

Кожна мова має власну теку під [`languages/`](languages/) з README,
лінками на завантаження та метаданими:

| Мова | Код | Тека | Downloads |
|---|---|---|---|
| Українська | `uk` | [`languages/uk/`](languages/uk/) | [v1.0.0](../../releases/tag/v1.0.0) |

Нові мовні пари — внески спільноти. Скопіюй
[`languages/_template/`](languages/_template/), заповни README, додай
обидва архіви до тегованого release, відкрий PR. Деталі у
[docs/conversion.md](docs/conversion.md).

---

## Як встановити (UI SelenaCore)

1. Пройди wizard і дійди до дашборда на своєму пристрої SelenaCore.
2. Відкрий **Налаштування → Переклад**.
3. Прокрути до розділу **Встановити власну Helsinki-модель**.
4. Для напрямку `input`:
   - Введи код мови (наприклад, `uk`).
   - Обери **мова → en (input)**.
   - Завантаж `helsinki-<lang>-en-input.tar.gz`.
   - Натисни **Встановити**.
5. Для напрямку `output`:
   - Введи той самий код мови.
   - Обери **en → мова (output)**.
   - Завантаж `helsinki-en-<lang>-output.tar.gz`.
   - Натисни **Встановити**.
6. Пара тепер показує **Встановлена** — натисни **Активувати**, щоб
   зробити цю мову офлайн-перекладачем за замовчуванням.

---

## Структура архіву (що всередині кожного tar.gz)

Кожен архів містить повний CTranslate2 layout:

```
./
├── model.bin
├── config.json
├── source.spm
├── target.spm
└── shared_vocabulary.json
```

SelenaCore не активує архіви, у яких немає `source.spm` чи `target.spm`,
бо ctranslate2 без них не може токенізувати вхідний текст.

---

## Як сконвертувати власні моделі

Деталі — у [`docs/conversion.md`](docs/conversion.md). PR з новими
парами вітаються: оновіть `catalog.json` і прикріпіть архіви до
тегованого release.

---

## Ліцензія

Сконвертовані моделі наслідують ліцензію оригіналу
[Helsinki-NLP / opus-mt](https://github.com/Helsinki-NLP/Opus-MT) —
зазвичай **CC-BY-4.0**, якщо upstream репо не вказує інакше. Скрипти та
текст цього README — **MIT**.
