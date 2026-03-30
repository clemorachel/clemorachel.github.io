# How to publish your site on GitHub Pages

This is your personal site, ready to go. Here's how to get it live.

## What you'll end up with

A live site at `yourusername.github.io` (free, hosted by GitHub). Later you can add a custom domain like `rachelclemo.com` if you want.

## Step by step

### 1. Create a new repository on GitHub

- Go to https://github.com/new
- Name it exactly: `yourusername.github.io` (replace `yourusername` with your actual GitHub username, e.g. `rachelclemo.github.io`)
- Set it to **Public**
- Do NOT tick "Add a README file"
- Click **Create repository**

### 2. Upload the files

On the new empty repo page, click **"uploading an existing file"** (it's in the blue quick setup box).

Drag and drop these three files from the `jekyll-site` folder:
- `index.html`
- `_config.yml`
- `Gemfile`

Click **Commit changes**.

### 3. Enable GitHub Pages

- Go to your repo's **Settings** tab
- Click **Pages** in the left sidebar
- Under "Source", select **Deploy from a branch**
- Under "Branch", select **main** and **/ (root)**
- Click **Save**

### 4. Wait 1-2 minutes, then visit your site

Go to `https://yourusername.github.io` and your site should be live.

## Later: adding a custom domain (optional)

If you want `rachelclemo.com` instead of `yourusername.github.io`:

1. Buy a domain from Namecheap, Google Domains, or similar (about £10/year)
2. In your repo Settings > Pages, type your domain in the "Custom domain" box
3. Add DNS records with your domain provider (GitHub will tell you exactly what to add)
4. Wait for DNS to propagate (can take a few hours)

## Updating the site

To change content, just edit `index.html` directly on GitHub:
- Go to your repo
- Click on `index.html`
- Click the pencil icon to edit
- Make changes
- Click **Commit changes**

The site updates automatically in about 30 seconds.

## Updating "Discovery of the week"

Find this block in `index.html` and swap in the new link, title, author and date:

```html
<a href="YOUR_NEW_URL" target="_blank" class="discovery">
  <div class="discovery-title">New Article Title Here</div>
  <span class="discovery-source">Author Name · Publication · Month 2026</span>
</a>
```

## Before you publish: checklist

- [ ] Replace `rachel@example.com` with your real email address
- [ ] Check the LinkedIn URL is correct: `linkedin.com/in/rachel-clemo-3a376a33`
- [ ] Check the Highland Europe URL works
