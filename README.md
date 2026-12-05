# AutoHub demo: setup (works from a phone)

Repo: abababala/autohub-demo, branch main. Already set in config.yml.

## 1. Create the repo
GitHub, New repository. Name: autohub-demo. Public. Leave README, .gitignore and license OFF. Create.

## 2. Upload
Unzip the file on your phone. In the new repo tap "uploading an existing file", select ALL the files (index.html, admin.html, app.js, style.css, config.yml, settings.json, cars.json, rentals.json, README.md), then Commit changes. Everything sits at the top level on purpose, so no folders are needed.

## 3. Turn on the site
Repo Settings, Pages, Source: Deploy from a branch, Branch: main, folder: / (root), Save. If no build starts, edit README.md and commit to nudge it. In the Actions tab wait for a green tick on "pages build and deployment". The site will be at:
https://abababala.github.io/autohub-demo/

## 4. Token and login
GitHub profile photo, Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token. Repository access: only autohub-demo. Permission: Contents = Read and write. Copy the token, keep it private.
Open https://abababala.github.io/autohub-demo/admin.html , choose Sign in with token, paste it.

## Where things are in the admin
- Settings and content: logo and name, phone and WhatsApp numbers, currency, colors (dark or light), hero slides, finder, sections (order, on/off, colors, photos), sales and rental settings, add-ons, delivery, forms, floating WhatsApp button, footer.
- Cars for sale: one entry per car. Rentals: one entry per vehicle.

## Set up first
1. Brand and contact: put in your real name, logo, phone and WhatsApp numbers.
2. Cars: give each a "Link name" (lowercase letters and dashes, e.g. camry-2018-01). Never change it after publishing, because it is part of the car's web link.
3. Photos: upload 4 to 8 per car, under about 400 KB each, wide (landscape) photos work best.
4. Forms: paste a Formspree URL (or similar) as the endpoint in each form, then test.
5. Rentals: Booked dates, one per line, like 2026-12-10 to 2026-12-15. Dates here hide the car from searches that overlap them.

## Things to know
- Saving in the admin updates the live site in 1 to 3 minutes.
- Estimates are guides only. There are no online payments and no live calendar: you mark cars Reserved, Sold or Rented out yourself.
- Saved and compared cars are kept on the visitor's own phone.
- Share previews (the image and text WhatsApp shows for the link) are set in the og: lines at the top of index.html. They are the same for every page.
