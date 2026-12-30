# How the PDF is built

Markdown is the source. The PDF is generated from the Markdown, so the two never drift apart.

## Where the tools live

The build tools are not in this repo. They sit in the private archive repo `ardituran/idris-ardi-resume-history`, folder `tools/`:

| File | Job |
| --- | --- |
| `typst/md2typst.js` | Turns a resume Markdown file into a Typst document |
| `typst/README.md` | Compiler download, font files, and the approved spacing values |
| `ats-check.js` | Reads the PDF text and checks 19 resume points, so an ATS can parse it |
| `check-no-secrets.sh` | Pre-commit check that blocks a credential value |

This repo keeps its own copy of `check-no-secrets.sh` in `tools/` for the pre-commit hook.

## Steps

Run from `tools/` in the archive repo. The compiler is Typst 0.15.1 and the fonts are Arimo Regular, Bold, and Italic.

```bash
cd tools
npm install
node typst/md2typst.js ../Idris-Ardi-Resume-WFO-EN.md resume.typ
SOURCE_DATE_EPOCH=0 .build/typst-x86_64-unknown-linux-musl/typst compile \
  --font-path .build/fonts resume.typ ../Idris-Ardi-Resume-WFO-EN.pdf
```

`SOURCE_DATE_EPOCH=0` keeps the PDF byte-identical between builds.

## Checks after building

1. Open the PDF and look at it. Layout is a human judgement.
2. Run `node ats-check.js <resume.md> <resume.pdf>`. It must print `19/19 lulus, 0 gagal`.
3. Confirm the number of experience bullets matches the Markdown file. The ATS check counts them.
4. Copy the new dated file and its PDF into this repo, then copy the dated Markdown over the alias without a date, and rebuild the alias PDF the same way.

## Layout rules to keep

- One column. Two columns scramble the reading order for parsers.
- Arimo only, because it is metric-compatible with Arial.
- No letter spacing on headings, no tables, no icons, no skill bars, no text inside images.
- Line leading 0.84em and bullet gap 0.58em since 2026-12-23, so page 2 keeps at least 34.8pt of footer space.
