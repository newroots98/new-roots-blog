# New Roots

A static, editorial-style blog for women building new lives abroad — built with plain HTML, CSS, and vanilla JavaScript. No backend, no build step, no framework. It's designed to be hosted for free on Netlify and maintained through Claude.

---

## 1. What this project is

- Every page is a real `.html` file (`index.html`, `about.html`, etc.), except **article** and **category** pages, which are single templates (`article.html`, `category.html`) that read from a central content file, `js/posts.js`, using a URL parameter (`?slug=` or `?cat=`).
- All articles live in **`js/posts.js`** as a list of plain JavaScript objects. This is the only file you need to touch to publish new content.
- All branding (name, tagline, nav links, social links) lives in **`config/site.js`**.
- All visual design lives in **`css/style.css`**.

```
/
├── index.html              Homepage
├── article.html            Article template (reads ?slug=...)
├── category.html           Category template (reads ?cat=...)
├── about.html
├── contact.html
├── search.html
├── privacy.html
├── terms.html
├── 404.html
│
├── css/
│   └── style.css           All design/styling
│
├── js/
│   ├── posts.js             ★ ALL ARTICLE CONTENT LIVES HERE
│   ├── main.js               Header, footer, homepage, newsletter
│   ├── article.js             Article page rendering
│   ├── category.js            Category page rendering
│   └── search.js              Search logic
│
├── config/
│   └── site.js               ★ BRAND NAME, TAGLINE, LINKS
│
├── images/                   SVG placeholder images
├── sitemap.xml
├── robots.txt
├── CLAUDE_PUBLISHING_GUIDE.md ★ How to publish new articles via Claude
└── README.md                  This file
```

---

## 2. Deploy it for free (GitHub + Netlify)

### Step 1 — Create a GitHub repository
1. Go to [github.com](https://github.com) and sign in (create a free account if needed).
2. Click **New repository**. Name it something like `new-roots-blog`. Keep it public or private — either works with Netlify's free tier.
3. Don't initialize with a README (you already have one).

### Step 2 — Upload the files
**Easiest option (no command line):** on your new repo's page, click **"uploading an existing file"** and drag in every file and folder from this project, then commit.

**Command-line option:**
```bash
cd new-roots-blog
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/new-roots-blog.git
git push -u origin main
```

### Step 3 — Connect GitHub to Netlify
1. Go to [netlify.com](https://netlify.com) and sign up free (you can sign up with your GitHub account).
2. Click **Add new site → Import an existing project**.
3. Choose **GitHub**, then select your `new-roots-blog` repository.
4. Netlify will ask for a build command and publish directory. Since this site has **no build step**, leave the build command blank and set the publish directory to `.` (a single dot, meaning the root of the repo).
5. Click **Deploy site**.

That's it — Netlify gives you a free URL like `random-name-123.netlify.app`, and every time you push a change to GitHub, it automatically redeploys.

### Step 4 — Rename your free domain (optional)
In Netlify: **Site settings → Domain management → Options → Edit site name.** Change it to something like `new-roots.netlify.app`. If you later buy a real domain (e.g. `newroots.com`), you can connect it from the same screen at no extra cost from Netlify.

---

## 3. How to publish a new article

**See `CLAUDE_PUBLISHING_GUIDE.md`** — this is the main workflow. In short:
1. Come back to this conversation (or a new one) with Claude.
2. Say "Publish this article on my blog" and paste your article text.
3. Claude edits `js/posts.js` for you and gives you the updated file.
4. You replace `js/posts.js` in your GitHub repo (or ask Claude to do it if working from your Claude account with GitHub connected).
5. Netlify automatically redeploys — no other files need to change.

---

## 4. Common changes

| I want to... | Do this |
|---|---|
| **Change the brand name** | Edit `name` in `config/site.js`. It updates the header, footer, and page titles automatically. |
| **Change the tagline** | Edit `tagline` and `description` in `config/site.js`. |
| **Add a new category** | Add an entry to `categories` and `nav` in `config/site.js`, then use that category's `slug` in new articles in `js/posts.js`. |
| **Replace an article's image** | Change the `image:` field for that article in `js/posts.js` to a new path, e.g. `images/my-photo.jpg`. Upload the image file into the `images/` folder. |
| **Feature an article on the homepage** | Set `featured: true` on that article in `js/posts.js`. Only one featured article shows as the big homepage feature at a time (the most recent one marked `featured: true`). |
| **Change navigation links** | Edit the `nav` array in `config/site.js`. |
| **Change colors or fonts** | Edit the `:root` variables at the top of `css/style.css`. |
| **Connect the newsletter form to a real email service** | See the comment inside `wireNewsletterForms()` in `js/main.js` — swap the placeholder submit handler for your provider's (Mailchimp, ConvertKit, Buttondown, etc.) embed code or API call. |

---

## 5. Things intentionally NOT included

- **No login/admin panel.** Claude is your content manager, GitHub is your storage, Netlify is your host. There's nothing to log into on the site itself.
- **No backend, database, or paid API.** Everything runs as static files.
- **No real newsletter delivery yet.** The signup form is built and ready, but not wired to a provider — see the table above.
- **No contact-form email delivery yet.** The form UI works, but needs a service like Formspree, Netlify Forms, or similar to actually send email. Netlify Forms is a particularly easy free option since you're already hosting there — ask Claude to wire it up when you're ready.

---

## 6. If something looks broken after deploying

- **Blank page / articles missing:** open the browser console (right-click → Inspect → Console) and look for a red error. Most often this means a stray comma or quote was introduced in `js/posts.js` — ask Claude to check the file's syntax.
- **Images not showing:** confirm the `image:` path in `js/posts.js` matches a real file in the `images/` folder, including capitalization.
- **Old content still showing after a push:** Netlify usually redeploys within a minute or two. Check the **Deploys** tab in your Netlify dashboard to confirm the latest deploy succeeded.
