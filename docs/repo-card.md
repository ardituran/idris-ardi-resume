# Repo notes

Repo overview, FAQ, and docs index kept out of [README.md](../README.md).

## Repo card

- **What is this?** My public resume in Markdown and PDF, in two versions: on-site Jakarta (`WFO`) and remote, both in English. Each version has a dated file and a stable alias without a date.
- **What is it for?** Sending one link to a recruiter that always shows the newest resume. The alias file never changes its name, so old links keep working.
- **How is it updated?** Edit the newest dated Markdown file, copy it over the alias, build the PDF from the Markdown, then commit on a branch and open a pull request. The steps are in [build-pdf.md](build-pdf.md).
- **What do I need?** Any text editor to read it. To rebuild a PDF you need Node.js, Typst 0.15.1, and the three Arimo fonts; the tools live in the private repo `ardituran/idris-ardi-resume-history`.
- **What are the limits?** Only the current version is shown here. Older files are in the private archive repo; the current Indonesian version is in `internal/`. Every number on the resume comes from Squash TM or Jira, and I check each line before sending.

### Frequently asked questions

**Which file do I send for a Jakarta office role?** `Idris-Ardi-Resume-WFO-EN.pdf`. For a remote role, `Idris-Ardi-Resume-Remote-EN.pdf`.

**Why are there files with a date and files without?** The dated file is the version I keep. The file without a date is the alias I share, refreshed on every update.

**Where do older versions live?** In the private repo `ardituran/idris-ardi-resume-history`, one folder per date.

## Docs

| File | Content |
| --- | --- |
| [build-pdf.md](build-pdf.md) | How the PDF is built from the Markdown and how to check it |
| [maintain-with-ai.md](maintain-with-ai.md) | AI prompts and rules for editing the resume safely |
| [internal/README.md](../internal/README.md) | The extra versions that are not shown on the front page |
