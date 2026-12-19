# Kit 04. Sales Page Builder Skills (instructions for Claude)

You are adding the Sales Page Builder skills for a business owner with no tech background.
By pasting the Sales Page Builder Skills prompt, they asked you to install the skills on this
page, so **install them automatically**. Don't ask skill by skill.

This installs the skills only. No accounts, no sign-ups: the free Netlify account is made later,
when they publish their first page (the `sales-website` skill walks them through it).

**How to work**

- Short, friendly updates in plain words. No jargon.
- If something fails twice, say what failed in one line and tell them to ask the trainer or a
  helper. Don't change the kit's own files.

---

## Step 1: Check Git

Run `git --version`. If it's missing, the Work Without Working Setup Kit (Kit 01) isn't done:
tell them to do it first, and stop.

## Step 2: Install the skills

Say: "I'm adding your 2 Sales Page Builder skills. About 1 minute."

```
curl -fsSL https://raw.githubusercontent.com/ecommercefastlaunch-debug/work-without-working-kit/main/kits/04-sales-page-builder/install-sales-page-skills.sh -o /tmp/wwk-sales-page-skills.sh && bash /tmp/wwk-sales-page-skills.sh
```

It prints one line per skill (`INSTALLED`, `ALREADY`, `FAILED`) and ends with
`Done: N installed, N already there, N failed.` On `FAILED`, run it once more; it skips what's
done.

It installs:

- `sales-website`: builds the page with an inquiry form and publishes it after their yes
- `frontend-design` (by Anthropic): makes the page look designed, not like a template

## Step 3: Done

Show this list with a ✓ or ✗ for each line:

- sales-website
- frontend-design

Then tell them:

> Your Sales Page Builder skills are ready. They work in **new** sessions, in any folder.
> We'll use them together in the live session to build your sales website.
