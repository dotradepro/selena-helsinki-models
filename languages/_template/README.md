# &lt;Language Name&gt; (&lt;code&gt;) ↔ English

Template for new language contributions. Copy this folder to
`languages/<iso-639-1-code>/` and fill in.

| Field | Value |
|---|---|
| Language code | `<code>` |
| Language name | &lt;English name&gt; / &lt;Native name&gt; |
| Input upstream | [`Helsinki-NLP/opus-mt-&lt;…&gt;-en`](https://huggingface.co/Helsinki-NLP/) |
| Output upstream | [`Helsinki-NLP/opus-mt-en-&lt;…&gt;`](https://huggingface.co/Helsinki-NLP/) |
| Release | [`v&lt;x.y.z&gt;`](../../releases) |
| Archive size | ~… MB each |
| Quantisation | int8 / float16 |

## Downloads

- **Input (&lt;code&gt; → en):** `helsinki-<code>-en-input.tar.gz`
- **Output (en → &lt;code&gt;):** `helsinki-en-<code>-output.tar.gz`

## Install

Same flow as all other languages — see [root README](../../README.md).

## Notes

Anything specific to this language: known quality issues, why this
upstream model variant, any post-conversion tweaks.
