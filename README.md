# Idris Ardi - Resume

My resume, in Markdown and PDF. Both files always have the same content.

## Repo card

- **What is this?** My public resume in Markdown and PDF, in two versions: on-site Jakarta (`WFO`) and remote, both in English. Each version has a dated file and a stable alias without a date.
- **What is it for?** Sending one link to a recruiter that always shows the newest resume. The alias file never changes its name, so old links keep working.
- **How is it updated?** Edit the newest dated Markdown file, copy it over the alias, build the PDF from the Markdown, then commit on a branch and open a pull request. The steps are in [docs/build-pdf.md](docs/build-pdf.md).
- **What do I need?** Any text editor to read it. To rebuild a PDF you need Node.js, Typst 0.15.1, and the three Arimo fonts; the tools live in the private repo `ardituran/idris-ardi-resume-history`.
- **What are the limits?** Only the current version is shown here. Older files are in `internal/` or in the private archive repo. Every number on the resume comes from Squash TM or Jira, and I check each line before sending.

### Frequently asked questions

**Which file do I send for a Jakarta office role?** `Idris-Ardi-Resume-WFO-EN.pdf`. For a remote role, `Idris-Ardi-Resume-Remote-EN.pdf`.

**Why are there files with a date and files without?** The dated file is the version I keep. The file without a date is the alias I share, refreshed on every update.

**Where do older versions live?** In the private repo `ardituran/idris-ardi-resume-history`, one folder per date.

## Docs

| File | Content |
| --- | --- |
| [docs/build-pdf.md](docs/build-pdf.md) | How the PDF is built from the Markdown and how to check it |
| [docs/maintain-with-ai.md](docs/maintain-with-ai.md) | AI prompts and rules for editing the resume safely |
| [internal/README.md](internal/README.md) | The extra versions that are not shown on the front page |

## Resume files

| Target | Markdown | PDF |
| --- | --- | --- |
| On-site roles in Jakarta, English | [Markdown](Idris-Ardi-Resume-WFO-EN.md) | [PDF](Idris-Ardi-Resume-WFO-EN.pdf) |
| Remote roles, English | [Markdown](Idris-Ardi-Resume-Remote-EN.md) | [PDF](Idris-Ardi-Resume-Remote-EN.pdf) |

The two links above are stable aliases. They always point to the newest version, so a saved link does not break when I update the file.

- The current dated versions are `Idris-Ardi-Resume-WFO-EN-2026-12-30.md` and `Idris-Ardi-Resume-Remote-EN-2026-12-30.md`, with the PDF files next to them.
- The alias and the dated file hold identical content. The alias is refreshed whenever a new dated version is added.
- The `2026-12-30` files replace one sentence in Summary: `I also use Kilo Code in Cursor to help with automation scripts.` becomes `I take ownership of the product I test and adapt quickly to new teams.` They also remove Kilo Code from the AI-assisted tooling line, which now reads `AI-assisted tooling: Multica agents, Gemini, Perplexity` (Indonesian: `Perkakas AI: agent Multica, Gemini, Perplexity`). Page count and spacing are unchanged.
- The `2026-12-23` files add one line to Technical Skills: `Performance testing (exposure): k6`. The spacing between bullet items and the line height were lowered slightly so both English versions still fit two pages. The dates and other wording are unchanged.
- The `2026-12-01` files carry the same wording as `2026-11-26`. The date marks the republish, not a rewrite.
- Both versions are ATS-oriented: one column, no tables, no icons, no skill bars, no text inside images. The text stays selectable, so a screening tool reads the same content a person sees.
- The Jakarta version marks the location as Jakarta Greater Area and does not mention remote availability.
- The remote version adds the time zone (UTC+7, WIB), remote availability, and a line about working in English.

## What I send, and when

- Applying to an on-site role in Jakarta that uses English: the Jakarta version.
- Applying to a remote role: the remote version.
- Applying anywhere else: either version, or ask me for a tailored one.

## How I keep versions

- File names carry the modification date, written as `YYYY-MM-DD` in Jakarta time (UTC+7), for example `2026-12-01`.
- Markdown is the source. The PDF is generated from it, so the two never drift apart.
- This page shows only the versions I send. Older files and every change live in my private archive, `ardituran/idris-ardi-resume-history`.
- Other versions exist but are not listed here. I keep them in `internal/` so this page stays short.

## A little about me

I am a QA Engineer with more than 10 years of experience in manual and exploratory testing. I have worked in six fields: government procurement, education technology, fintech, e-commerce, SaaS, and IT services.

Since 2024 I have been helping maintain Playwright scripts, and I am still learning automation. I keep a small automation portfolio here: [hotel-planisphere-bdd-playwright-typescript](https://github.com/ardituran/hotel-planisphere-bdd-playwright-typescript). It shows how I write test cases and how I work, more than how clever my code is.

I am still learning, and I would rather say that honestly than pretend to be an expert.

## How this resume is made

I write this resume with AI help, and I put that here on purpose. The wording goes through an assistant, and the PDFs are built by a script from the Markdown, not typed by hand.

Every number on it comes from Squash TM or Jira, and anyone who asks can open it. The claims are mine, and I check each line before sending it.

## Contact

- Email: idris.ardi.qa@gmail.com
- LinkedIn: https://www.linkedin.com/in/idrisardi
- GitHub: https://github.com/ardituran
