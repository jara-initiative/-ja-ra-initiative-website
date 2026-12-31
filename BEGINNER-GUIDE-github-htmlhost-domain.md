# JA RA Website — Beginner Guide: GitHub + htmlhost + Your Own Domain
Prepared 29 Dec 2026 for Latifat. Plain steps, no prior experience assumed.

## The 3 pieces (think of it like this)
- **GitHub** = your filing cabinet + history. Your website files live there; every change is saved with a note (a "commit").
- **htmlhost.co** = your shopfront. It takes the files and puts them live on the internet with a link.
- **Domain** (e.g. jarainitiative.org) = your signboard address. You buy it yearly from a registrar; DNS records point it to your shopfront.

## What I already prepared for you
- `index.html` — the full JA RA website in one file (animation included)
- `README.md` — project description for GitHub
- ZIP of the folder for easy upload

## Step 1 — Put the project on GitHub (15 mins, browser only)
1. Go to github.com, create a free account (use info4jara@gmail.com if you want it under JA RA).
2. Click **+ → New repository**. Name: `ja-ra-initiative-website`. Public. Create.
3. Click **Add file → Upload files**. Drag in `index.html` and `README.md`. Click **Commit changes**.
4. Done — your project is on GitHub. Every future update: upload the new index.html the same way and commit with a short note like "Update hero text".

## Step 2 — Publish on htmlhost.co (5 mins)
1. Go to htmlhost.co. Drag the ZIP/folder (or index.html) onto the page.
2. Preview opens. Check phone + desktop sizes.
3. Click **Publish**, sign in with Google, GitHub or email link.
4. You get a live link like `ja-ra-initiative.htmlhost.site`. Share that.
Note: Free = 1 active site. Custom domain on htmlhost needs Pro or a paid add-on (~$5/yr per domain on Free, check current pricing).

## Step 3 — Your own domain
1. Buy the domain from a registrar (Namecheap, Porkbun, Cloudflare, or a Nigerian registrar for .ng). Ideas to check: jarainitiative.org / .com / .ng — availability/price must be checked at purchase; .org suits a social enterprise.
2. In htmlhost Settings → Domains, add your domain. It shows a CNAME record to copy.
3. At your registrar, open DNS settings, add that CNAME record exactly as shown.
4. Wait minutes to 24h. HTTPS (padlock) is automatic.
Alternative: GitHub Pages and Netlify connect custom domains free — if htmlhost domain cost bothers you, publish the same GitHub repo there instead and point the domain there. Files don't change.

## Updating the site later
Edit here with me → I export a fresh index.html → you upload to GitHub (commit) + re-drop on htmlhost (same link updates). Or learn the CLI later: `npm i -g htmlhost-cli`, `htmlhost login`, `htmlhost deploy`.

## Beginner learning resources (free)
- htmlhost Docs — publish, CLI, custom domains: https://htmlhost.co/docs
- htmlhost guide: How to host an HTML file: https://htmlhost.co/guides/how-to-host-html-file
- htmlhost vs GitHub Pages (which to use when): https://htmlhost.co/vs/github-pages
- Deploying a site (GitHub → hosting → domain, beginner workshop): https://guides.dino.icu/guides/guide-to-web-dev-05-deploying-a-site/
- Host a website free + custom domain steps: https://prakvion.com/blog/host-website-for-free
- MDN Web Docs (learn HTML/CSS properly): https://developer.mozilla.org/en-US/docs/Learn
- freeCodeCamp Responsive Web Design (hands-on): https://www.freecodecamp.org/learn/2022/responsive-web-design/
- GitHub Skills (learn GitHub by doing): https://skills.github.com/

## Safety rules
- Never put passwords/API keys in index.html or GitHub — visitors can see everything in the page.
- Keep domain + GitHub + htmlhost accounts under an email you control; turn on 2-factor authentication.
- Renew the domain yearly; set auto-renew.
