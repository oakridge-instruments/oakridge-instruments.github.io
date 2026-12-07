# oakridge-instruments.com

Static site for Oakridge Instruments Ltd. Plain HTML and CSS, no build step, hosted on GitHub Pages.

## Structure
- `index.html` home page: hero, services, selected work, about, contact
- `projects/` one page per project (`libs.html`, `instrument-template.html` to copy)
- `assets/css/style.css` all styling
- `assets/img/` logo and images (`logo-leaf.png` header mark, `logo-full.png` full logo)
- `CNAME` custom domain for GitHub Pages

## Preview locally
    python3 -m http.server 8000
then open http://localhost:8000

## Deploy on GitHub Pages (company organization)
Hosted from the `oakridge-instruments` GitHub organization. `ORG` below is `oakridge-instruments`.

1. On GitHub: profile menu > Your organizations > New organization > Free plan. Name it `ORG`, owner is your personal account.
2. Create a public repo `ORG/ORG.github.io` and push these files to `main`.
3. Organization Settings > Pages > Add a domain: verify `oakridge-instruments.com` (adds a TXT record at the registrar). Do this before step 5.
4. At the domain registrar, remove the Google Sites records and add:
   - `www` CNAME to `ORG.github.io`
   - apex `@` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - apex `@` AAAA records: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
5. Repo Settings > Pages: Source "Deploy from a branch", `main`, `/ (root)`. Custom domain `www.oakridge-instruments.com` (already in the `CNAME` file). Tick "Enforce HTTPS" once the certificate is issued (can take up to an hour).
6. In Google Sites, unpublish the old site or remove the custom domain mapping there.
