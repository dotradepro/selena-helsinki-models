# SelenaCore · Pre-converted Helsinki translate models

Pre-converted [Helsinki-NLP / opus-mt](https://github.com/Helsinki-NLP/Opus-MT)
translation models in **CTranslate2** layout, ready to drop into
[SelenaCore](https://github.com/dotradepro/SelenaCore) via
**Settings → Translation → Upload custom Helsinki model**.

Each language ships as **two archives** (a full pair needs both):

- `<lang>-en` — input direction: your language → English
- `en-<lang>` — output direction: English → your language

Both must be uploaded before the pair flips to **Active** in the UI.

---

## Available models

> UA readme: [README.uk.md](README.uk.md).

See [`catalog.json`](catalog.json) for the machine-readable list. Direct
downloads are published as [GitHub Releases](../../releases).

| Language | Code | Input archive | Output archive | Notes |
|---|---|---|---|---|
| Ukrainian | `uk` | [helsinki-uk-en-input.tar.gz](../../releases/download/v1.0.0/helsinki-uk-en-input.tar.gz) | [helsinki-en-uk-output.tar.gz](../../releases/download/v1.0.0/helsinki-en-uk-output.tar.gz) | From `opus-mt-tc-big-zle-en` / `opus-mt-tc-big-en-zle` |

More language pairs accepted as community contributions — see
[docs/conversion.md](docs/conversion.md).

---

## How to install (SelenaCore UI)

1. Finish the wizard and reach the dashboard on your SelenaCore device.
2. Open **Settings → Translation**.
3. Scroll to **Upload custom Helsinki model**.
4. For the `input` direction:
   - Enter the language code (e.g. `uk`).
   - Select **lang → en (input)**.
   - Pick `helsinki-<lang>-en-input.tar.gz`.
   - Click **Install**.
5. For the `output` direction:
   - Enter the same language code.
   - Select **en → lang (output)**.
   - Pick `helsinki-en-<lang>-output.tar.gz`.
   - Click **Install**.
6. The pair now shows **Installed** — click **Activate** to make it the
   default offline translator.

---

## Archive layout (what's inside each tar.gz)

Every archive contains the full CTranslate2 runtime layout:

```
./
├── model.bin
├── config.json
├── source.spm
├── target.spm
└── shared_vocabulary.json
```

SelenaCore refuses to activate archives missing `source.spm` or
`target.spm`, since ctranslate2 can't tokenise without them.

---

## How to convert your own models

Check [`docs/conversion.md`](docs/conversion.md). Contributions welcome —
open a PR that updates `catalog.json` and attaches the archives to a
tagged release.

---

## License

The converted models inherit their source licence from
[Helsinki-NLP / opus-mt](https://github.com/Helsinki-NLP/Opus-MT) —
**CC-BY-4.0** unless otherwise noted by the upstream repo. This repo's
scripts and README content are **MIT**.
