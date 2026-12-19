# Kit 04 Sales Page Builder (instructions for Claude)

You are setting up the Sales Page Builder for a business owner with no tech background, so
Claude can build their one-page sales website with an inquiry form and publish it for free.
By pasting the Kit 04 prompt, they asked you to install everything on this page, so **install
it automatically**. Don't ask step by step.

**How to work**

- Short, friendly updates in plain words. No jargon.
- Never type passwords or codes. Account sign-ups and logins are done by the owner.
- If something fails twice, say what failed in one line and tell them to ask the trainer or a
  helper. Don't change the kit's own files.

---

## Step 1: Check the tools

Say: "I'm setting up your Sales Page Builder. About 5 to 10 minutes."

Run `git --version` and `node --version` (needs 20 or newer). If either is missing, the
Work Without Working Setup Kit (Kit 01) isn't done: tell them to do it first, and stop.

## Step 2: Install the skills

```
curl -fsSL https://raw.githubusercontent.com/ecommercefastlaunch-debug/work-without-working-kit/main/kits/04-sales-page-builder/install-sales-page-skills.sh -o /tmp/wwk-sales-page-skills.sh && bash /tmp/wwk-sales-page-skills.sh
```

It prints one line per skill (`INSTALLED`, `ALREADY`, `FAILED`) and ends with
`Done: N installed, N already there, N failed.` On `FAILED`, run it once more; it skips what's
done.

It installs:

- `sales-website`: builds the page with an inquiry form and publishes it after their yes
- `frontend-design` (by Anthropic): makes the page look designed, not like a template

## Step 3: Get the publishing tool ready

Run `npx -y netlify-cli --version` (downloads Netlify's publishing tool the first time; say it
takes a minute). Show the version in one line.

## Step 4: Free Netlify account

Netlify hosts their sales website for free, with a working inquiry form.

1. Say: "Next, a free Netlify account. That's where your page will live. I'll open the
   sign-up page; sign up with your email or Google, and tell me when you're in. No card needed."
2. Open `https://app.netlify.com/signup` in their browser (Mac: `open <url>`; Windows:
   `start <url>`). If they already have an account, they just log in.
3. When they say they're in, run `npx -y netlify-cli login`. A browser page opens: **they**
   click **Authorize**. Wait.
4. Check with `npx -y netlify-cli status`: it shows their email. Never type their password.

If Netlify asks for a card or a paid plan, stop: they don't need one. Tell them to skip it.

## Step 5: Done

Show this list with a ✓ or ✗ for each line:

- Sales website skills installed (sales-website, frontend-design)
- Publishing tool ready
- Logged in to Netlify as <their email>

Then tell them:

> Your Sales Page Builder is ready. Start a **new** Code session in your WORK FOLDER and say:
> "Use sales-website to build my sales website for [my business]." Claude asks you a few
> questions, shows you the page, and publishes it only when you say yes.
>
> Do the Sales and Marketing Skills too (`kits/02-skills`) if you haven't: they help write
> your offer and your page copy.
