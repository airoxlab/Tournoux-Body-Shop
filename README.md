# Tournoux's Body Shop: sample site

A one-page sample website for **Tournoux's Body Shop**, a family-owned collision repair and auto painting shop in Alliance, Ohio. Phone and text: (330) 904-3668.

Live URL (planned): https://tournoux-body-shop.apps.airoxlab.com/

## What's here

- `index.html`: the whole site in one file (inline CSS and JS; Google Fonts Bowlby One, Atkinson Hyperlegible and Permanent Marker). Mobile-first and dark-mode aware, with a sticky Call/Text bar on phones. Sections: hero, at-a-glance strip, services, the "guess the color" Pontiac repaint, work photos, about, free-estimate form, contact.
- The estimate form opens the visitor's texting app with a message to (330) 904-3668 (name, phone, vehicle, what they need, what happened, insurance claim yes/no/not sure, notes) and reminds them to attach photos of the damage. If the texting app doesn't open, it shows the message to copy.
- `img/`: WebP photos and `og.jpg` (1200x630 share image).
- Sendra tracking: the tracker script, `data-section` / `data-track` names, and a `Quote request sent · <service>` event on the form.

## Sources

The shop's own Facebook page (https://www.facebook.com/tournouxbodyshop/) and its Google Maps listing.

- "Family owned" and "trusted for over 30 years for auto painting and collision repair": the Facebook intro, shown as the shop's own words.
- "Free Estimates" and "Collision Repair & Painting": the shop sign in its own photo.
- Photos and captions: the shop's Facebook posts (2017-2018) and one photo from its Google listing. No stock photos.
- Address: the Google listing. No hours, prices, reviews or ratings are shown because none are published in readable form.

## Deploy

Static files only. Upload the folder to any static host with `index.html` at the root. No build step. Canonical, Open Graph and JSON-LD already point at the live URL above.
