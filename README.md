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

Each language has its own folder under [`languages/`](languages/) with a
per-language README, download links and metadata:

| Language | Code | Folder | Downloads |
|---|---|---|---|
| Ukrainian | `uk` | [`languages/uk/`](languages/uk/) | [v1.0.0](../../releases/tag/v1.0.0) |

New language pairs land as community contributions. Copy
[`languages/_template/`](languages/_template/), fill in the README, attach
both archives to a tagged release, open a PR. Details in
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

## Support

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/dotradepro)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/dotradepro)

If this project is useful to you, you can support it and my other open-source projects — sponsorship pays for test hardware, servers and development time. Thank you!

## License

The converted models inherit their source licence from
[Helsinki-NLP / opus-mt](https://github.com/Helsinki-NLP/Opus-MT) —
**CC-BY-4.0** unless otherwise noted by the upstream repo. This repo's
scripts and README content are **MIT**.
