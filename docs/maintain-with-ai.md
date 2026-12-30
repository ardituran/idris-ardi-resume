# Maintain this repo with AI

This repo is my public resume. An AI assistant can help tighten a line, but it must never add a claim I cannot prove.

## 1. Open the repo in VS Code

```bash
git clone https://github.com/ardituran/idris-ardi-resume.git
cd idris-ardi-resume
git config core.hooksPath .githooks
```

The hook blocks a commit that carries a credential value.

## 2. Rules the AI must follow

1. Never add a number, a date, a company, a title, or a tool that I have not proved. Every number comes from Squash TM or Jira.
2. Keep the wording honest about what I am still learning. Do not upgrade "exposure" to "experience".
3. Keep both English versions in step, and the Indonesian version in `internal/` too when it exists.
4. Do not change layout values. The spacing in [build-pdf.md](build-pdf.md) is approved and checked by the ATS check.
5. Do not edit a dated file after it has been sent. Add a new dated file instead.
6. Never write the contact email or phone number into a prompt, a commit message, or a public page other than the resume itself.
7. Show the diff before saving. One wording change per pull request.

## 3. Ready-to-paste prompts

### Explain this repo to me

```
Read README.md, internal/README.md, and docs/build-pdf.md.
Explain in 10 lines of simple English:
- which files are the current resume and which are old
- how the alias file works
- how the PDF is built and checked
- what I must not change
Do not change any file.
```

### Rewrite one line without adding claims

```
Here is one line from my resume: <paste line>.
Here is the proof: <paste the Jira or Squash number and what it says>.
Rewrite it shorter, simple English, same meaning, same number.
Do not add anything the proof does not support. Give two options only.
```

### Check both versions match

```
Compare Idris-Ardi-Resume-WFO-EN.md and Idris-Ardi-Resume-Remote-EN.md.
List every difference in wording, not counting the location, time zone, and
remote availability lines. Tell me which differences look unintentional.
Do not edit anything.
```

### Check before commit

```
Run git status and git diff --stat.
Tell me: which files changed, whether a dated file was edited in place,
whether both the Markdown and the PDF changed, and whether any credential
appears in the diff. Also list the branch name rule I should follow.
Do not commit until I say "oke".
```

## 4. Where to change what

| I want to change | File to open |
| --- | --- |
| The current English resume | `Idris-Ardi-Resume-WFO-EN-<date>.md` and `Idris-Ardi-Resume-Remote-EN-<date>.md` |
| The shared link | The alias files without a date |
| The Indonesian resume | `internal/Idris-Ardi-Resume-WFO-ID-<date>.md` |
| How the PDF is built | [build-pdf.md](build-pdf.md) |

## 5. Check before commit

1. `git status --short` shows only the files you meant to change.
2. The dated Markdown and the alias hold identical content: `diff` them.
3. The PDF was rebuilt after the last Markdown change.
4. The ATS check prints `19/19 lulus, 0 gagal` for every changed version.
5. No credential in the diff. The hook already checks this.
6. Branch name follows `ardituran/<type>/<YYYY-MM-DD>-<summary>`.
