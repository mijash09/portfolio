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

## Hosting

The site is hosted free on **Cloudflare Pages**, connected to this GitHub repository, at **https://mijashbhugai.com.np**.
Any change committed to the `main` branch is published automatically within about a minute.

## Common edits

- **Update your CV:** replace `assets/Mijash_Bhugai_CV.pdf` with a new file of the same name.
- **Change your photo:** replace `assets/mijash-bhugai.jpg`. A portrait about 900 px wide on a white background works best.
- **Edit text:** open `index.html`. Each section is marked with an `id`: `about`, `publication`, `research`, `experience`, `projects`, `education` and `skills`.
- **Add a paper or project link:** inside the matching entry, add a line like `<p><a class="lk" href="URL">Paper (PDF)</a></p>`.
- **Colours:** change the variables at the top of `styles.css`, such as `--navy` and `--link`.
- **"Last updated" date:** it's in the footer of `index.html`.

## Preview on your computer

Open `index.html` in any browser.
