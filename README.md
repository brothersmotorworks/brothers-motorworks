# Brothers Motorworks website

Static site, no build step. Open `index.html` or deploy the folder to any static host.

- `index.html` – the whole site (SEO meta, AutoRepair + FAQPage structured data, appointment request form)
- `styles.css`, `assets/` – styles, recreated logo, share image, icons
- `robots.txt`, `sitemap.xml`, `llms.txt` – crawler and AI-search files

## Where the content came from
- Name, address, phone, hours, rating, review counts, payment types and the shop description: the
  Google Business listing, read 2026-12-08.
- "Family owned since 1985", the email address, the web address and the six window services: the shop's
  sign and window lettering in photos on the Google listing.
- Reviews: eight real Google reviews copied word for word (… marks a shortened review), linked to the originals.
  The 4.8 rating and 167/158 counts are typed in; update them by hand.
- The logo is a recreation of the shop sign in web fonts, not the original artwork. Swap in the real
  file if the shop has one.

## Before launch
0. The site is set to no-index for previewing. Undo the two `PREVIEW` notes in `index.html` and `robots.txt`.
1. Have the shop confirm: ASE certification, "all makes and models", that they call before extra work,
   the service list, and that info@brosmotorworks.com is checked.
2. Set `FORM_ENDPOINT` near the bottom of `index.html` so appointment requests are delivered without
   opening the visitor's email app.
3. brosmotorworks.com is registered with DNS at Nexcess and currently shows the host's placeholder page
   with an invalid HTTPS certificate. Point it at wherever this site is hosted.
