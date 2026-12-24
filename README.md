# Md Asduzzaman Kiron — Academic Portfolio

A single-file academic portfolio website for **Md Asduzzaman Kiron**, Lecturer in Economics at Varendra University, Rajshahi, Bangladesh.

The whole site is one self-contained HTML file (`md-asduzzaman-kiron-portfolio.html`) — all photos and styles are embedded inside it, so there are no other files to manage. It works on desktop, mobile, dark mode, and print.

**Powered by [ZenIT BD](https://zenitbd.com/)**

---

## How to push to GitHub and deploy (GitHub Pages — free)

### Step 1: Create a repository on GitHub

1. Go to [github.com](https://github.com) and log in.
2. Click the **+** button (top right) → **New repository**.
3. Repository name: `kiron-portfolio` (or any name you like).
4. Keep it **Public** (GitHub Pages needs a public repo on the free plan).
5. Do **not** tick "Add a README file" — we will push our own.
6. Click **Create repository**.

### Step 2: Prepare the files on your computer

Put these two files in one folder, for example `kiron-portfolio/`:

```
kiron-portfolio/
├── index.html      ← rename md-asduzzaman-kiron-portfolio.html to index.html
└── README.md       ← this file
```

> **Important:** GitHub Pages shows `index.html` as the homepage, so the main file **must** be renamed to `index.html`.

### Step 3: Push with Git (terminal)

Open a terminal inside the `kiron-portfolio` folder and run, one line at a time:

```bash
git init
git add .
git commit -m "Add Md Asduzzaman Kiron academic portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/kiron-portfolio.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git asks you to log in, follow the browser login it opens.

**No terminal?** On the empty repository page, click **"uploading an existing file"**, then drag and drop `index.html` and `README.md`, and click **Commit changes**. That works too.

### Step 4: Turn on GitHub Pages

1. Open your repository on GitHub → **Settings** (top menu of the repo).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Branch: **main**, folder: **/ (root)** → click **Save**.
5. Wait 1–2 minutes, then refresh the Pages settings page. Your live link will appear:

```
https://YOUR-USERNAME.github.io/kiron-portfolio/
```

That link is permanent and free — share it with anyone.

### Step 5: Updating the site later

Whenever you get a new version of the HTML file:

1. Rename it to `index.html` and replace the old one in your folder.
2. Run:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages updates automatically in 1–2 minutes. (If you see the old version, press `Ctrl + F5` to hard-refresh.)

---

## Optional: use your own domain later

If you buy a domain (for example from Porkbun or Namecheap):

1. Repo **Settings → Pages → Custom domain** → type your domain → **Save**.
2. At your domain provider, add DNS records pointing to GitHub Pages:
   - `A` records for the root domain: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Or a `CNAME` record for `www` pointing to `YOUR-USERNAME.github.io`
3. Tick **Enforce HTTPS** once it becomes available.

---

## Notes

- The HTML file is about 6 MB because all photos are embedded — that is normal and it still loads fine.
- Do not rename or delete `index.html` in the repo, or the site will stop showing.
- Profile data was compiled from the official Varendra University faculty profile, ResearchGate, Google Scholar, ORCID, and LinkedIn (verified December 2026). ResearchGate figures (RI Score, reads, citations, h-index) change over time.
