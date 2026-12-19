# Kit 04: Sales Page Builder

Claude builds your one-page sales website: your offer, a big button, and an inquiry form so
interested people can reach you. It shows you the page first and publishes it free on
[Netlify](https://www.netlify.com) only when you say yes. You get your own link
(`yourbusiness.netlify.app`) and an email for every inquiry.

Do the [Work Without Working Setup Kit](../01-setup) first. It installs Node.js and Git.

## Install

Paste this in Claude (Code tab):

```
Set me up with the Sales Page Builder from https://github.com/ecommercefastlaunch-debug/work-without-working-kit. Read kits/04-sales-page-builder/SETUP.md and install it for me. I'll allow what's needed.
```

About 5 to 10 minutes. You sign up for a free Netlify account and click Authorize yourself;
Claude never types your password.

**Skills only** (no accounts yet, about 1 minute). The masterclass pre-work uses this one; the
free Netlify account is made later, when you publish your first page:

```
Add my Sales Page Builder skills from https://github.com/ecommercefastlaunch-debug/work-without-working-kit. Read kits/04-sales-page-builder/SKILLS.md and install them for me.
```

## What it installs

| Skill | What it does |
|---|---|
| `sales-website` | Asks about your business, builds the page with an inquiry form, shows it to you, publishes after your yes, and helps you test it and turn on email alerts ([skills/sales-website](skills/sales-website/SKILL.md)) |
| `frontend-design` | Makes the page look designed, not like a template. By Anthropic, from [github.com/anthropics/skills](https://github.com/anthropics/skills) |

Installed by [install-sales-page-skills.sh](install-sales-page-skills.sh) from
[sales-page-skills.tsv](sales-page-skills.tsv) into `~/.claude/skills`, so they work in every folder.
Plus the Netlify publishing tool (`netlify-cli`, run with `npx`).

## Use it

Start a **new** Code session in your WORK FOLDER and say:

```
Use sales-website to build my sales website for [my business].
```

Your page is saved in `WORK FOLDER/<project>/Outputs/website/`.
