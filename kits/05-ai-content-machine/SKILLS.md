# Kit 05. AI Content Machine Skill (instructions for Claude)

You are adding the AI Content Machine skill for a business owner with no tech background.
By pasting the AI Content Machine prompt, they asked you to install it, so **install it
automatically**. No accounts or sign-ups are needed.

**How to work**

- Short, friendly updates in plain words. No jargon.
- If something fails twice, say what failed in one line and tell them to ask the trainer or a
  helper. Don't change the kit's own files.

---

## Step 1: Check Git

Run `git --version`. If it's missing, the Work Without Working Setup Kit (Kit 01) isn't done:
tell them to do it first, and stop.

## Step 2: Install the skill

Say: "I'm adding your AI Content Machine skill. About 1 minute."

```
curl -fsSL https://raw.githubusercontent.com/ecommercefastlaunch-debug/work-without-working-kit/main/kits/05-ai-content-machine/install-content-machine-skills.sh -o /tmp/wwk-content-machine-skills.sh && bash /tmp/wwk-content-machine-skills.sh
```

It prints one line per skill (`INSTALLED`, `ALREADY`, `FAILED`) and ends with
`Done: N installed, N already there, N failed.` On `FAILED`, run it once more; it skips what's
done.

It installs:

- `ai-content-machine`: coaches them through the 8 steps (customer research, content ideas,
  hooks, video scripts, captions, creative direction, CTA, 7-day plan), one question at a time,
  and saves their plan in a file so they can run it again every week

## Step 3: Done

Show this list with a ✓ or ✗:

- ai-content-machine

Then tell them:

> Your AI Content Machine is ready. It works in **new** sessions. Open a new session in your
> business's folder and type: **Build my AI Content Machine**. Claude will ask you one question
> at a time and challenge your answers until your content is ready to post.
