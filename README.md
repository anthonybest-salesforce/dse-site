# DSE Site - Static Clone

A static clone of [dse.anthonybest.com](https://dse.anthonybest.com) deployed to Heroku.

## Setup

The site was cloned from the live Squarespace site. Assets (images, fonts, CSS, JS) continue to load from Squarespace's CDN, so the site will display correctly as long as those URLs remain accessible.

## Deploy to Heroku

### Prerequisites

- [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) installed
- Heroku account

### Steps

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Initialize git** (if not already)
   ```bash
   git init
   git add .
   git commit -m "Initial commit - static DSE site"
   ```

3. **Create Heroku app**
   ```bash
   heroku create your-app-name
   ```
   Or let Heroku generate a name:
   ```bash
   heroku create
   ```

4. **Deploy**
   ```bash
   git push heroku main
   ```
   If your branch is `master`:
   ```bash
   git push heroku master
   ```

5. **Open your site**
   ```bash
   heroku open
   ```

### Custom Domain (Optional)

To use a custom domain like `dse.anthonybest.com`:

```bash
heroku domains:add dse.anthonybest.com
```

Then add the CNAME record from your DNS provider pointing to the Heroku DNS target shown.

## Local Development

```bash
npm install
npm start
```

Visit http://localhost:3000

## Notes

- The site is a single-page portfolio; all content is in `index.html`
- External assets load from Squarespace CDN (images.squarespace-cdn.com, assets.squarespace.com, etc.)
- If the original Squarespace site is taken down, CDN assets may eventually stop loading
