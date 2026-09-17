# Laraque Family Foundation INC

The official website for the Laraque Family Foundation INC, a 501(c)(3) nonprofit supporting individuals and families on the path toward affordable housing and homeownership through education, resources, mentorship, and community support.

Live site: [laraquefamilyfoundation.org](https://laraquefamilyfoundation.org)

## Contents

| File | What It Holds |
| --- | --- |
| `CNAME` | Custom domain for GitHub Pages |
| `index.html` | Home, Mission, Events, and Donate |
| `contact.html` | Contact page with form and details |
| `images/` | Source photos at full resolution |

## How The Pages Work

`index.html` holds four pages that switch with the address bar, so the whole site loads once and moves instantly between sections.

| Page | Address |
| --- | --- |
| Home | `#/` |
| Our Mission | `#/our-mission` |
| Full mission page | `#/mission` |
| Contact | `contact.html` |
| Our Events | [landsquadretreat.com](https://www.landsquadretreat.com/) |
| Donate | [communitybuildersclassic.org/sponsors](https://communitybuildersclassic.org/sponsors) |
| Pilot Project | [communitybuildersclassic.org](https://communitybuildersclassic.org) |

Each page begins with a comment banner such as `<!-- ====== EVENTS ====== -->`. Search for the banner to find the section you want to edit.

## Editing

No build step, no dependencies, no framework. Open the file, change the text, save, commit. GitHub Pages redeploys in about a minute.

To edit in the browser: open the file in this repo, click the pencil icon, make the change, then commit at the bottom of the page.

### Colors And Type

Every color and font flows from the token block at the top of the `<style>` tag:

```css
--forest:#0A2A20;   /* dark surfaces: hero, footer, quote panel */
--emerald:#12503A;  /* primary: buttons, links, accents */
--brass:#B08D57;    /* warm neutral: rules and small labels */
--shell:#F7F4ED;    /* warm off white section background */
--ink:#111614;      /* headings and body emphasis */
```

Headings are Playfair Display, body text is Inter, both from Google Fonts. Change `--display` or `--text` to swap either one.

`contact.html` carries its own copy of the stylesheet so it works standalone. Change a color or font in both files.

### Photos And The Logo

Images are embedded directly in the HTML as base64, so they render with no folder dependency, no broken links, and no upload step. The `images/` folder keeps the same files at full resolution for reuse elsewhere.

To swap a photo, replace the long `src="data:image/webp;base64,..."` value with a normal path such as `images/home-kitchen.jpg`.

## Still To Do

1. Contact form connected to a handler that delivers to admin@laraquefamilyfoundation.org
2. A payment processor, if donations should be taken on the site rather than by email

For the contact form, [Formspree](https://formspree.io) or Netlify Forms both work without a backend. Add the endpoint to the form `action` and remove the placeholder script.

## Hosting

Served by GitHub Pages from the `main` branch. The `CNAME` file points the custom domain, with DNS records managed at the domain registrar. HTTPS is issued automatically.

## Contact

Laraque Family Foundation INC
501(c)(3) nonprofit, EIN 99-3616070
28210 Paseo Drive, Suite 190-310, Wesley Chapel, FL 33543
admin@laraquefamilyfoundation.org
(813) 723-0825

© 2026 Laraque Family Foundation INC. All Rights Reserved.
