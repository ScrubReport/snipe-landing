# Deploy the Snipe landing page (GitHub Pages)

Goal: get a real `https://<username>.github.io/snipe-landing/` URL to paste into the Skimlinks application. Free, no domain, ~5 minutes.

Git repo is already initialized in this folder with the first commit. You just need to create a repo on GitHub and push.

## Before you push — 2 things to swap in `index.html`

The file ships with two clearly-marked placeholders. Both are optional but you should at least do #2.

### 1. (Optional) Waitlist form action

Around line ~190 of `index.html`:

```html
<form action="https://formspree.io/f/REPLACE_WITH_YOUR_FORM_ID" method="POST">
```

Options:
- **Easiest** — delete the `<form>...</form>` block. Page still looks great without it.
- **Quick** — sign up at [formspree.io](https://formspree.io) (free), create a form, paste its action URL over `REPLACE_WITH_YOUR_FORM_ID`.
- **Mailto fallback** — replace the form with `<a href="mailto:you@gmail.com?subject=Snipe%20waitlist">Email me when TestFlight opens →</a>`

### 2. Footer contact email

Around line ~210:

```html
<span><a href="mailto:hello@example.com">Contact</a></span>
```

Swap for your real email. `austinselftech@gmail.com` per your git config, or any address you check.

After editing, commit the changes:

```sh
cd /Users/kingkayaban/Desktop/Snipe/landing
git add .
git commit -m "Wire up form + contact email"
```

## Push to GitHub — three steps

### Step 1: Create an empty repo on GitHub

1. Go to [github.com/new](https://github.com/new)
2. Repository name: **`snipe-landing`** (this becomes part of your URL)
3. **Public** (required for free GitHub Pages — Private Pages needs Pro)
4. **Do NOT** check "Add a README" or "Add .gitignore" — we already have those locally
5. Click "Create repository"

After creating, GitHub shows you a "push an existing repository from the command line" snippet. Copy the URL from it (looks like `https://github.com/YOUR_USERNAME/snipe-landing.git`).

### Step 2: Connect + push

Replace `YOUR_USERNAME` with your actual GitHub handle:

```sh
cd /Users/kingkayaban/Desktop/Snipe/landing
git remote add origin https://github.com/YOUR_USERNAME/snipe-landing.git
git push -u origin main
```

If git asks you to authenticate: GitHub no longer accepts passwords on the command line. Use a [personal access token](https://github.com/settings/tokens) (pick "classic", grant `repo` scope) as the password. Or set up SSH keys (slightly more upfront, easier long-term).

### Step 3: Enable GitHub Pages

1. In your new repo on GitHub, click **Settings** (top nav)
2. In the left sidebar, click **Pages**
3. Under "Source," select:
   - Branch: **`main`**
   - Folder: **`/ (root)`**
4. Click **Save**

GitHub will build the site. It takes ~30–90 seconds for the first deploy. Refresh the Pages settings page — you'll see a green banner with your live URL:

```
https://YOUR_USERNAME.github.io/snipe-landing/
```

That URL is what you paste into Skimlinks.

## After deploy

1. Open the URL on your phone to make sure mobile looks right
2. Paste it into the Skimlinks application's "Website URL" field
3. Save the URL — you'll also use it in the Meta Wearables application and eventual App Store listing
4. Optional: add it to your GitHub profile bio, social handles, etc.

## Editing later

The page is one self-contained `index.html` with embedded CSS. Edit, then:

```sh
git add index.html
git commit -m "What changed"
git push
```

GitHub Pages re-deploys automatically on every push to `main`. Usually visible within 30–60 seconds.

## Going to a custom domain later (when ready to spend $)

If you later buy `snipeapp.com` (or whatever), GitHub Pages supports it for free:

1. Add a `CNAME` file to the repo containing your domain
2. Configure DNS at your domain registrar (instructions in repo Settings → Pages once enabled)

Total cost: ~$12/year for the domain. No hosting fee. Skip until launch.

## What this page does NOT have (intentional v1 minimalism)

- No screenshots (don't have them yet)
- No analytics (GitHub doesn't give you stats; if you want them, swap to Vercel later — they offer free analytics)
- No favicon (can add an emoji favicon — drop `<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>👓</text></svg>">` in `<head>` to use a 👓 emoji)
- No press, no testimonials, no big "Download" button (premature)

Resist adding these until they're real. A spare page is more credible than one stuffed with placeholders.
