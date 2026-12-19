# Centennial-FCU
It's a Centennial federal credit union bankSince it's a practice project, I'll build a small static starter site in your repo folder: plain HTML, CSS, and JS, with a fictional-brand disclaimer.

I've finished building the site and am packaging it for you now.

The starter site is in **Centennial-FCU-site.zip**. It's plain HTML, CSS, and JS with no build step, and it has three pages:

- **Home** has a live loan payment calculator in the hero, a three-step "join" section, and a short pitch for why a credit union.
- **Rates** has savings, certificate, and loan tables with placeholder numbers.
- **Contact** has branch details and a front-end-only contact form that sends nothing.

Every page has a skip link, visible keyboard focus, a responsive layout, and reduced-motion support. A banner and footer on every page say it's a fictional practice project. The pine green and brass palette is deliberately different from the usual template look, and the type is Source Serif 4 with Public Sans.

I can't push to your GitHub account, so to get it into the repo, unzip it into your local clone of `Centennial-FCU`, then run:

```
git add .
git commit -m "Add static starter site"
git push
```

To preview it, open `index.html` or run `python3 -m http.server 8000` in the folder. I haven't checked it in a browser, so look it over before committing.

Good next steps would be GitHub Pages hosting, a locations page, or turning the pages into shared components in React or Next.js. Which of those would you like?