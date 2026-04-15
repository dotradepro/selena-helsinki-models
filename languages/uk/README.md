# Ukrainian (uk) ↔ English

Pre-converted opus-mt pair for SelenaCore.

| Field | Value |
|---|---|
| Language code | `uk` |
| Language name | Ukrainian / Українська |
| Input upstream | [`Helsinki-NLP/opus-mt-tc-big-zle-en`](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-zle-en) |
| Output upstream | [`Helsinki-NLP/opus-mt-tc-big-en-zle`](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-en-zle) |
| Release | [`v1.0.0`](../../releases/tag/v1.0.0) |
| Archive size | ~211 MB each |
| Quantisation | int8 |

## Downloads

- **Input (uk → en):** [`helsinki-uk-en-input.tar.gz`](https://github.com/dotradepro/selena-helsinki-models/releases/download/v1.0.0/helsinki-uk-en-input.tar.gz)
- **Output (en → uk):** [`helsinki-en-uk-output.tar.gz`](https://github.com/dotradepro/selena-helsinki-models/releases/download/v1.0.0/helsinki-en-uk-output.tar.gz)

## Install

**Settings → Translation → Upload custom Helsinki model** in SelenaCore.
Enter lang code `uk`, pick the matching direction, attach the archive.
Upload both directions before activating the pair.

## Notes

The `zle` (east-slavic) variants cover Ukrainian better than the narrower
`opus-mt-uk-en` pair because they were trained on a richer corpus.
Quality is noticeably higher on idiomatic phrases.
