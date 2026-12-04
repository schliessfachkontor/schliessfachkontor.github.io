SCHLIESSFACHKONTOR — GitHub Pages website
Live URL after deployment: https://schliessfachkontor.github.io/

CONTENTS
- index.html
- bereich.html         (internal object area: access code L68-KH004#B21, topics KH004 / KH004bis)
- locker-key-logo.png   (original logo: hero image, favicon, og/twitter image, schema logo)
- locker-key-mark.png   (transparent logo: header, contact panel, footer)
- robots.txt
- sitemap.xml
- README.txt

WHY AN ORGANIZATION
GitHub Pages hostnames are always <account>.github.io. Publishing from a personal
account would produce <username>.github.io/... . A free organization named
"schliessfachkontor" gives a neutral hostname instead.

Public: the site, the organization name, the repository, the files, and the first commit
(already authored as SCHLIESSFACHKONTOR, not as your personal account).
Private: your ownership of the organization, billing details, contact email, and your
membership — keep it private under Organization → People so the org page does not list
your account.

DEPLOY (the folder is already a prepared git repository)
1. Signed in as yourself, create the organization:
   GitHub → Your organizations → New organization → Free.
   Name: schliessfachkontor (exact spelling).
   Use an email you control for GitHub notifications; it is not shown on the website.
2. In that organization create the repository:
   Name: schliessfachkontor.github.io  (exactly — this is the organization site repo)
   Visibility: Public.
   Do not add a README, .gitignore or license; the repository must start empty.
3. In this folder run:
     git push -u origin main
   Git will ask you to sign in once with your GitHub account. The commit already has a
   neutral author, so the public history shows SCHLIESSFACHKONTOR.
4. Repository → Settings → Pages → Build and deployment:
   Source: Deploy from a branch; Branch: main; Folder: /(root); Save.
5. Wait about a minute, then open https://schliessfachkontor.github.io/

If GitHub created the repository with a README and rejects the push, delete that README in
the GitHub web UI first (or run git pull --rebase origin main), then push again.

IF THE REPOSITORY MUST BE RECREATED
Only if the .git folder is missing. In this folder run:

  git init -b main
  git config user.name "SCHLIESSFACHKONTOR"
  git config user.email "deploy@schliessfachkontor.invalid"
  git add .
  git commit -m "Publish SCHLIESSFACHKONTOR website"
  git remote add origin https://github.com/schliessfachkontor/schliessfachkontor.github.io.git
  git push -u origin main

The repository-local git identity is set to the brand, so later commits made from this
folder stay neutral. Change it with git config user.name / user.email if you ever want
personal attribution.

BROWSER UPLOAD (easier, but not private)
Add file → Upload files → drag the files into the drop zone → Commit changes.
Commits created in the browser are authored by your personal GitHub account and stay
visible in the public history, so prefer the prepared git repository above.

GOOGLE LENS / INDEXING
- The page, robots.txt and sitemap.xml are written for https://schliessfachkontor.github.io/ .
  Do not rename or move the files: the canonical, og:image and sitemap URLs are absolute.
- Verify the site in Google Search Console as a URL-prefix property for
  https://schliessfachkontor.github.io/ (HTML file or meta tag method), then submit
  https://schliessfachkontor.github.io/sitemap.xml and request indexing of the homepage.
- Indexing takes days, not minutes. Google Lens can only return this page after Google has
  crawled and indexed the page and the logo image.
- Keep the repository and the Pages site public. Do not add noindex tags or robots rules.
- Once indexed, test by giving Google Lens a screenshot of the logo.

IMPORTANT BEFORE PUBLIC LAUNCH
- The contact button uses a placeholder address (kontakt@example.com). Replace it with a
  real address or remove the button.
- This is fictional game-world website copy. It intentionally does not invent a German
  company registration number, VAT ID, physical address, certifications, or customer
  claims. Do not present it as a real registered company without verifying the details.
- A public German business site normally needs an Impressum and a Datenschutzerklärung.
  They are absent on purpose because the required company details do not exist.
- Google Lens discovery is not guaranteed, even after indexing.
