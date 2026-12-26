# IndieRoots — studio site

Static GitHub Pages site for [https://indieroots.in/](https://indieroots.in/).

IndieRoots builds simple apps for people who run things in India.

- [RentVelo](https://rentvelo.indieroots.in/) — rent management for landlords
- [GymKarta](https://gymkarta.indieroots.in/) — gym management for gym owners

## Pages

- `/` Home
- `/products/` RentVelo and GymKarta
- `/about/` Studio
- `/contact/` `indierootsapps@gmail.com`

## Local preview

```bash
cd indieroots-site
python3 -m http.server 8780
```

Open http://127.0.0.1:8780/

## Editing notes

- Store links, page copy and JSON-LD are written directly in each page.
- The Organization is always `https://indieroots.in/#org`, the same id the GymKarta site uses. Keep it.
- GymKarta's Instagram and YouTube go in the GymKarta `sameAs`, not in the Organization.
- Update `lastmod` in `sitemap.xml` when a page really changes.
- Check new screenshots for real names, phone numbers and emails before adding them to `assets/`.

## Deploy

This folder should be its **own** GitHub repository (not the RentVelo site). `gh` on this machine currently has an expired login.

```bash
cd indieroots-site
git init -b main
git add -A
git commit -m "Add IndieRoots studio site"
gh auth login
gh repo create indieroots-site --public --source=. --remote=origin --push
```

Then:

1. GitHub repo Settings → Pages → Deploy from `main` `/`.
2. Custom domain: `indieroots.in` (turn HTTPS on after DNS).
3. Follow `DNS.md`. Do **not** change the `rentvelo` DNS record.
4. Follow `SEARCH-CONSOLE.md`.

The `CNAME` file in this repo must stay `indieroots.in`.
# indieroots-site
