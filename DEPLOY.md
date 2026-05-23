# Deploy the Snipe landing page

Goal: get a real `https://<something>.vercel.app` URL you can paste into the Skimlinks application. ~5 minutes, free, no domain needed.

## Before you deploy — 2 things to swap in `index.html`

The file ships with two clearly-marked placeholders. Both are optional but you should at least do #2.

### 1. (Optional) Waitlist form action

Around line ~190 of `index.html`:

```html
<form action="https://formspree.io/f/REPLACE_WITH_YOUR_FORM_ID" method="POST">
```

Options, ordered by effort:

- **Easiest — remove the form entirely.** Delete the `<form>...</form>` block. The page still looks fine without it. Skimlinks doesn't need a working form, just a real-looking site.
- **Quick (~5 min) — wire up Formspree.** Free tier, no credit card.
  1. Sign up at [formspree.io](https://formspree.io)
  2. Create a new form, name it "Snipe waitlist"
  3. Copy the form's action URL (looks like `https://formspree.io/f/abc123xyz`)
  4. Paste it over the `REPLACE_WITH_YOUR_FORM_ID` URL in `index.html`
- **Skip the form, use a mailto link.** Replace the whole `<form>...</form>` block with:
  ```html
  <p><a class="btn" href="mailto:you@yourdomain.com?subject=Snipe%20waitlist">Email me when TestFlight opens →</a></p>
  ```

### 2. Footer contact email

Around line ~210:

```html
<span><a href="mailto:hello@example.com">Contact</a></span>
```

Swap `hello@example.com` for an email you actually check. Doesn't have to be a custom-domain email — a Gmail is fine.

## Deploy — pick one method

### Method A — drag-and-drop (recommended, no CLI needed)

1. Go to [vercel.com/new](https://vercel.com/new) and sign in (free account)
2. Look for "Deploy without Git" or the import dropdown
3. Drag the entire `landing/` folder into the upload zone
4. Vercel auto-detects it as a static site, deploys in ~30 seconds
5. You get a URL like `https://snipe-abc123.vercel.app` — that's your URL for the Skimlinks application

### Method B — Vercel CLI

If you already have Node + npm installed:

```sh
npm i -g vercel
cd /Users/kingkayaban/Desktop/Snipe/landing
vercel
```

Follow the prompts (link to your account, accept defaults). You get a URL the same way.

### Method C — GitHub + Vercel

If you want to keep editing the landing page over time:

1. Create a new GitHub repo (e.g. `snipe-landing`), push the `landing/` folder to it
2. Go to vercel.com/new, import the repo
3. Vercel auto-deploys on every push to `main`

Choose this if you'll iterate. Choose A if you just want a URL right now.

## Pick a good project name

Vercel will let you set the project slug, which becomes the URL. Pick something readable:

- ✅ `snipe` → `snipe.vercel.app`
- ✅ `snipe-app` → `snipe-app.vercel.app`
- ❌ Don't accept Vercel's auto-generated `landing-xyzpdq` — looks unprofessional in the Skimlinks form

If `snipe.vercel.app` is taken, try `snipe-iOS`, `getsnipe`, `snipe-meta`, etc.

## After deploy

1. Open the URL on your phone to make sure it looks right (mobile is most reviewers' first view)
2. Test the waitlist form by submitting your own email (if you set up Formspree)
3. Paste the URL into the Skimlinks application's "Website URL" field
4. Save the URL — you'll also use it in the Meta Wearables application and eventual App Store listing

## Editing later

The page is one self-contained `index.html` file with embedded CSS. Edit it in any text editor.

- **Change copy:** just edit text between tags. Refresh browser.
- **Change colors:** edit the `:root { --bg, --ink, --muted, --accent, --line }` block near the top
- **Add an image:** drop a JPEG into the folder, reference it with `<img src="filename.jpg">`
- **Redeploy:** depends on method — drag the folder again, or push to GitHub, or run `vercel --prod`

## What this page does NOT have (intentional v1 minimalism)

- No screenshots (don't have them yet)
- No analytics (we'll see traffic in Vercel's free analytics if you enable them)
- No favicon (can add an emoji favicon: `<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>👓</text></svg>">` in `<head>`)
- No press, no testimonials, no big "Download" button (premature)
- No login

Resist adding these until they're real. A spare page is more credible than a busy one stuffed with placeholders.
