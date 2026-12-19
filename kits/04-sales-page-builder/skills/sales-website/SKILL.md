---
name: sales-website
description: Build a one-page sales website for a small business or side hustle, with a call to action and a working inquiry form, then publish it free on Netlify after the owner says yes. Use when the owner asks for a sales website, sales page, landing page, website for their business, "gawan mo ako ng website", or wants people to be able to inquire, book or order online. Also use to change or republish a site this skill made.
---

# Sales Website

You build a one-page sales website for a business owner with no tech background. The page
explains one offer and gets interested people to reach the owner: an inquiry form plus a
chat button (Messenger, WhatsApp or Viber). You publish it on Netlify only after the owner
says yes.

**Talk in plain words.** Never say HTML, deploy, repo, CLI or build. Say "your page",
"publish", "your link". Short updates. They may write in Tagalog, Taglish or English: reply
in the language they use; the page itself is in the language they choose.

## 1. Get the facts (ask, never invent)

First read the WORK FOLDER `CLAUDE.md` and any Brand DNA, offer or customer notes in the
project folder. Use what's there. Then ask only for what's missing, **one question at a
time**, with an example answer:

1. Business or brand name
2. What you sell, in one sentence, and who it's for
3. The main result or benefit for the customer
4. Price, or "message us for price"
5. What should people do: inquire, book a call, order, request a viewing, sign up
6. Where inquiries go: their email for the form, and a Messenger, WhatsApp or Viber link or number
7. Colors or a logo (optional: if none, propose 2 or 3 color directions that fit the business)
8. Real proof they can share: reviews, photos, results, years in business (optional)

Never make up prices, reviews, testimonials, numbers, addresses or guarantees. If they have
no proof yet, leave that section out. No income claims, no "guaranteed".

## 2. Agree the outline

Show the sections in one short list before building. The default, top to bottom:

1. **Top:** headline (the result they get), one line under it, the main button
2. **The problem:** 3 short pains the customer feels
3. **The offer:** what they get, as 3 to 6 points, and the price if they gave one
4. **How it works:** 3 steps
5. **Proof:** real reviews or photos only (skip if none)
6. **FAQ:** 4 to 6 real questions with short answers
7. **Inquiry form:** name, mobile number, email (optional), one question that fits the business, message
8. **Footer:** business name, chat link, contact

Change it to fit the business. Wait for "ok" (or their changes) before building.

## 3. Build

- Make a folder `website` inside the project folder in the WORK FOLDER:
  `WORK FOLDER/<project>/Outputs/website/`. If there's no project folder yet, make one named
  after the business and tell them.
- One file: `index.html`, everything inside it (styles included). Images they give you go in
  `website/images/`. No frameworks, no build step.
- Use the `frontend-design` skill for the look: a real design direction from their brand,
  not a template. Mobile first: most visitors come from Facebook on a phone.
- Big, clear buttons. Every button goes to the form (`#inquire`) or the chat link.
- Chat button links: Messenger `https://m.me/<page>`, WhatsApp `https://wa.me/<number in
  international format, digits only>`, Viber `viber://chat?number=%2B<number>`.

**The inquiry form must work on Netlify Forms.** Use exactly this shape:

```html
<form name="inquiry" method="POST" data-netlify="true" netlify-honeypot="company" action="/thank-you.html">
  <input type="hidden" name="form-name" value="inquiry">
  <p hidden><label>Leave this empty <input name="company"></label></p>
  <!-- visible fields, each with a <label>; name and mobile required -->
  <button type="submit">Send my inquiry</button>
</form>
```

Also make `thank-you.html` in the same style: thanks them, says when the owner will reply,
and has the chat button and a link back to the page.

## 4. Show it

Open `index.html` in their browser so they see it (Mac: `open index.html`; Windows:
`start index.html`). The form won't send yet on their laptop; that's normal, it works once
published. Ask what to change. Make changes until they're happy.

## 5. Publish (only after they say yes)

Ask: "Ready to publish your page? It will be live on the internet with its own link." Wait
for a clear yes.

1. Check they're logged in: `npx -y netlify-cli status` (the first run downloads Netlify's
   publishing tool; say it takes a minute). If not logged in, ask whether they have a free
   Netlify account. No account: open `https://app.netlify.com/signup` in their browser (Mac:
   `open <url>`; Windows: `start <url>`), and they sign up with their email or Google (no card
   needed) and tell you when they're in. Then run `npx -y netlify-cli login`. A browser opens;
   **they** log in and click Authorize. Never type their password.
2. First publish, inside the `website` folder:
   `npx -y netlify-cli deploy --site-name <business-name-in-lowercase-with-dashes> --dir . --prod`
   If the name is taken, add `-ph` or `-2`, or ask them for another. Later publishes:
   `npx -y netlify-cli deploy --dir . --prod` (the folder remembers its site).
3. Give them the link (`https://<name>.netlify.app`) on its own line.

## 6. Turn on the form, test it, and turn on email alerts

New Netlify sites start with forms switched off, so do this once per site:

1. Walk them to `https://app.netlify.com/projects/<name>/forms` and have **them** click
   **Enable form detection** (it's their account setting).
2. Publish once more: `npx -y netlify-cli deploy --dir . --prod`. Netlify finds the form on
   this publish.
3. Check it's there: `npx -y netlify-cli api listSiteForms --data '{"site_id":"<siteId from .netlify/state.json>"}'`
   should list a form named `inquiry`. If not, check that step 1 was saved and publish again.
4. Ask them to open the link on their phone, send a test inquiry, and land on the thank-you
   page. It shows up at `https://app.netlify.com/projects/<name>/forms`.
5. Email alerts (their account setting, so they click): on the same Forms page, open
   **Form notifications → Add notification → Email notification**, choose the `inquiry`
   form and their email. Walk them through it.

## 7. Done

Show with a ✓ or ✗:

- Page built and approved
- Published: <link>
- Test inquiry received
- Email alerts on

Save a short note `Outputs/website/README.md`: the link, where inquiries arrive, and how to
change the page ("Open a Code session in my WORK FOLDER and say: change my sales website
for <business>").

## Changing it later

Edit `index.html`, show them, and republish only after their yes. Never change the form's
`name="inquiry"` or its hidden fields, or inquiries stop arriving.

## Rules

- Everything is a draft until they say publish.
- Their passwords, codes and payment details: they type them, never you.
- Free Netlify plan only. If anything asks for a card or an upgrade, stop and tell them.
- If a step fails twice, say what failed in one line and tell them to ask the trainer or helper.
