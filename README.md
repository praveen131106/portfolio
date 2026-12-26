# Praveen Kumar Nayak - Portfolio

A single-page portfolio with light and dark mode. Images live in assets/. No framework, no build step: just `index.html` + `Praveen_Kumar_Nayak_Resume.pdf`.

## Edit your content
Open `index.html` and find the block that starts with:

    EDIT YOUR CONTENT HERE

Everything on the page (about text, numbers, projects, experience, skills, achievements, contact) comes from the `DATA` object there.

- **Add a project:** copy one `{ cat: ..., title: ... }` block inside `projects`, change the text. `cat` is `ai`, `embedded` or `vlsi`. Set `feat: true` to highlight it. Add links like `links: { "GitHub": "https://..." }`.
- **Update the resume:** replace `Praveen_Kumar_Nayak_Resume.pdf` with your new PDF (keep the same file name).
- **Change colours:** edit the `--bg`, `--rose`, `--dusk` values near the top of the `<style>` block.
- **Editing with AI:** paste `index.html` into Claude/ChatGPT and say e.g. "Add a new project to the DATA object: ...". Ask it to change only the DATA object.

## Deploy free (pick one)

### Option A - Vercel (recommended)
1. Create a GitHub repo named `portfolio`, upload `index.html`, `Praveen_Kumar_Nayak_Resume.pdf` and this README.
2. Go to https://vercel.com, sign in with GitHub, click **Add New -> Project**, import the `portfolio` repo.
3. Framework preset: **Other**. Leave build settings empty. Click **Deploy**.
4. You get a link like `portfolio-xxxx.vercel.app`. In Project -> Settings -> Domains you can rename it, e.g. `praveen-nayak.vercel.app`.
5. Every time you push a change to GitHub, Vercel updates the site automatically.

### Option B - Netlify (no GitHub needed)
1. Go to https://app.netlify.com/drop
2. Drag the whole `portfolio` folder onto the page. It's live in seconds.
3. Sign up to keep it and rename the site (Site settings -> Change site name).

### Option C - GitHub Pages
1. Create a repo named `praveen131106.github.io` and upload the files.
2. Settings -> Pages -> Source: deploy from branch `main`, folder `/root`.
3. Live at `https://praveen131106.github.io`.

## Test locally
Double-click `index.html` to open it in your browser.
