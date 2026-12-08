# Mijash Bhugai — Personal Website

A static personal website (HTML, CSS and a little JavaScript). It has no build step and no dependencies.

## Files

```
index.html                  all page content
styles.css                  design: colours, fonts, layout, mobile view
script.js                   active menu highlight, fade-in on scroll, footer year
assets/mijash-bhugai.jpg    portrait
assets/Mijash_Bhugai_CV.pdf CV used by "View CV" and "Download"
assets/favicon.svg          browser tab icon
```

## Publish on GitHub Pages (free)

1. On GitHub, create a new **public** repository named exactly `mijash09.github.io`.
2. Upload every file and the `assets` folder to the repository root, keeping the same structure.
3. Open the repository's **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two, the site is live at **https://mijash09.github.io/**.

## Connect mijashbhugai.com.np

The `CNAME` file in this folder already tells GitHub Pages to use **mijashbhugai.com.np**. Keep it in the repository.

1. **Cloudflare (free DNS):** create an account at cloudflare.com and click **Add a domain**. Enter `mijashbhugai.com.np`, choose the **Free** plan, and note the two nameservers Cloudflare gives you.
2. **Cloudflare DNS records:** in **DNS → Records**, add these and set each one to **DNS only** (grey cloud):
   - A `@` → `185.199.108.153`
   - A `@` → `185.199.109.153`
   - A `@` → `185.199.110.153`
   - A `@` → `185.199.111.153`
   - CNAME `www` → `mijash09.github.io`
3. **register.com.np:** sign in, open the domain and replace its nameservers with the two from Cloudflare. Mercantile approves the change by hand, which can take up to 24 hours.
4. **GitHub:** go to **Settings → Pages → Custom domain**, enter `mijashbhugai.com.np` and save. Once the DNS check passes, tick **Enforce HTTPS**.

## Common edits

- **Update your CV:** replace `assets/Mijash_Bhugai_CV.pdf` with a new file of the same name.
- **Change your photo:** replace `assets/mijash-bhugai.jpg`. A portrait about 900 px wide on a white background works best.
- **Edit text:** open `index.html`. Each section is marked with an `id`: `about`, `publication`, `research`, `experience`, `projects`, `education` and `skills`.
- **Add a paper or project link:** inside the matching entry, add a line like `<p><a class="lk" href="URL">Paper (PDF)</a></p>`.
- **Colours:** change the variables at the top of `styles.css`, such as `--navy` and `--link`.
- **"Last updated" date:** it's in the footer of `index.html`.

## Preview on your computer

Open `index.html` in any browser.
