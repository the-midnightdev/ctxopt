# ctxopt

Compare compact JSON and TOON before putting structured data into an LLM prompt. `ctxopt` reports byte counts and rough token estimates for both formats, so you can check whether converting a particular payload helps.

## Install and run

```sh
npm install @_ben/ctxopt
npx ctxopt analyze sample.json
```

Use [the sample file](sample.json) or replace `sample.json` with the path to your JSON file.

## Example

Using this repository’s `sample.json` with `@_ben/ctxopt` v0.1.0:

| Representation | Bytes | Estimated tokens |
| --- | ---: | ---: |
| Compact JSON | 131 | 33 |
| TOON | 74 | 19 |

That is **43.5% fewer bytes** and **42.4% fewer estimated tokens** for this sample. The token estimate rounds the character count divided by four up to the next integer; it is not a count from a model-specific tokenizer. Use your model’s tokenizer for a production token budget.

TOON does not always save space. For `[1,2,3]`, the same version reports **7 bytes for JSON** and **10 bytes for TOON**. Keep JSON when it is already smaller or the receiving system requires it.

## Develop locally

```sh
npm ci
npm run build
npm test
```
