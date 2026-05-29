# Build Your Personal Website

Welcome! By the end of this activity you'll have a personal website live on the
internet at `https://YOUR-USERNAME.github.io`, built from one of four templates.
No web-development experience needed. Budget about 30–45 minutes.

You'll edit a couple of text files, push them to GitHub, flip one setting, and
watch your site go live.

---

## 1. Pick a template

Look in the [`templates/`](templates) folder. Each is a complete, ready-to-deploy
site --- just pick the look you like:

| Template | Best for | What you get |
|---|---|---|
| **minimal** | Everyone. A clean, single-page intro. | Name, tagline, a few links, short bio. |
| **academic** | Research-y folks. | Bio + photo, news feed, auto-formatted publications list, CV link. |
| **tufte** | People who love writing & footnotes. | Wide-margin "handout" look with notes beside the text. |
| **industry** | Engineers / builders. | Hero header, skills, and a grid of project cards. |

Not sure? Start with **minimal** --- you can always switch later.

---

## 2. Create your repository

Your site lives in a repo with a very specific name. This is the one rule you
*must* get right:

> **Name the repository exactly `YOUR-USERNAME.github.io`**
> (for example, if your GitHub username is `jane-doe`, the repo is
> `jane-doe.github.io`).

1. Go to [github.com/new](https://github.com/new).
2. **Repository name:** `YOUR-USERNAME.github.io`
3. Set it to **Public**, check **Add a README**, and click **Create repository**.

---

## 3. Add the template files

Pick whichever route feels comfortable.

### Route A --- all in the browser (no tools to install)
1. Download this repo as a ZIP (green **Code** button → **Download ZIP**) and
   unzip it, **or** just open the `templates/<your-choice>/` folder here on GitHub.
2. In *your* new repo, click **Add file → Upload files**.
3. Drag in the **contents** of your chosen template folder --- that means the files
   *inside* `templates/minimal/` (like `_config.yml`, `index.md`, `_layouts/`,
   `assets/`), **not** the `minimal` folder itself.
4. Click **Commit changes**.

### Route B --- with Git on your computer
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
cd YOUR-USERNAME.github.io
# copy the contents of your chosen template in, e.g.:
cp -R /path/to/website_template/templates/minimal/. .
git add .
git commit -m "Add personal site"
git push
```

> ⚠️ Copy the **contents** of the template folder into the root of your repo.
> Your repo's top level should contain `_config.yml` and `index.md` (or
> `index.html`) directly --- not a nested `minimal/` folder.

---

## 4. Turn on GitHub Pages

1. In your repo, go to **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Set the branch to **`main`** and the folder to **`/ (root)`**, then **Save**.

GitHub now builds your site with Jekyll automatically. Give it 1–2 minutes, then
visit **`https://YOUR-USERNAME.github.io`**. 🎉

(If you push more changes later, the site rebuilds on its own --- no need to repeat
this step.)

---

## 5. Make it yours

Open **`_config.yml`** and edit the values at the top --- your name, tagline,
email, and social links. Then edit the main content:

- **minimal** → write your intro in `index.md`.
- **academic** → edit `_data/publications.yml` and `_data/news.yml`; drop a
  `headshot.jpg` and `cv.pdf` into `assets/`.
- **tufte** → edit the prose in `index.html`; copy a sidenote block to add notes.
- **industry** → edit `_data/projects.yml` and the `skills:` list in `_config.yml`;
  drop a `resume.pdf` into `assets/`.

Commit/push (or upload) again and your live site updates within a minute or two.

---

## Troubleshooting

- **Site shows a 404 or doesn't appear.** Double-check the repo name is *exactly*
  `YOUR-USERNAME.github.io`, and that `_config.yml` and `index.*` sit at the repo
  root (not inside a subfolder). Wait a couple minutes after the first push.
- **It built but looks unstyled.** Make sure the whole `assets/` folder came along.
- **Want a custom look?** All styling lives in `assets/css/`. Edit away.
- **Preview locally (optional, advanced).** With Ruby installed:
  `gem install bundler jekyll && jekyll serve` inside your repo, then open
  `http://localhost:4000`.

Have fun --- keep it simple and make it yours.
