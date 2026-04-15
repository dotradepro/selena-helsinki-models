# Converting your own Helsinki-NLP opus-mt model for SelenaCore

SelenaCore's Helsinki translator uses [CTranslate2](https://github.com/OpenNMT/CTranslate2)
runtime. Each language pair requires **two separate converted models** —
one per direction (`lang → en` and `en → lang`).

## 0. Prerequisites

- Python 3.10+
- `pip install transformers ctranslate2 sentencepiece`
- A few GB of free disk space per direction (raw HF model ~500 MB → CT2 ~250 MB).

## 1. Pick the upstream opus-mt pair

Browse [Helsinki-NLP on Hugging Face](https://huggingface.co/Helsinki-NLP)
and find the model for your language. For Ukrainian we use the
`zle` (east-slavic) family which covers `uk`:

- `Helsinki-NLP/opus-mt-tc-big-zle-en` — input (your lang → en)
- `Helsinki-NLP/opus-mt-tc-big-en-zle` — output (en → your lang)

For smaller languages try `Helsinki-NLP/opus-mt-<lang>-en` and
`Helsinki-NLP/opus-mt-en-<lang>`. Check availability before converting.

## 2. Convert one direction

```bash
ct2-transformers-converter \
    --model Helsinki-NLP/opus-mt-tc-big-zle-en \
    --output_dir uk-en \
    --copy_files source.spm target.spm \
    --quantization int8
```

Notes:
- `--copy_files source.spm target.spm` is mandatory — SelenaCore refuses
  archives without them.
- `--quantization int8` halves the model size with negligible quality
  loss on CPU. Use `--quantization float16` if you target GPU.

## 3. Package it

```bash
cd uk-en
tar czf ../helsinki-uk-en-input.tar.gz \
    model.bin config.json source.spm target.spm shared_vocabulary.json
```

The tar.gz must have files at the **root** (no nested directory). The
SelenaCore extractor does flatten one top-level folder if it finds
exactly one, but it's safest not to rely on that.

## 4. Upload via SelenaCore UI

Drop the archive into **Settings → Translation → Upload custom Helsinki
model**. Use direction `input` for `lang → en` and `output` for `en → lang`.

## 5. Repeat for the reverse direction

```bash
ct2-transformers-converter \
    --model Helsinki-NLP/opus-mt-tc-big-en-zle \
    --output_dir en-uk \
    --copy_files source.spm target.spm \
    --quantization int8
cd en-uk
tar czf ../helsinki-en-uk-output.tar.gz *
```

## Contributing to this repo

If you converted a new language pair and want to share:

1. Upload both archives to a release (open an issue asking for write
   access, or attach to a PR comment).
2. Update [`catalog.json`](../catalog.json) with the new row.
3. Open a PR against `main`.

The naming convention is strict so the SelenaCore UI can auto-suggest:

- Input:  `helsinki-<lang>-en-input.tar.gz`
- Output: `helsinki-en-<lang>-output.tar.gz`
