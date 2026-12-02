# May & May Law Firm PLLC — website

A static, bilingual (English/Spanish) website. No build step, no framework, no
database: plain HTML, one stylesheet of design tokens, one stylesheet of
layout, and about 200 lines of JavaScript. Upload the folder to any host and
it works.

```
index.html             Home
firm.html              The Firm
attorneys.html         Attorneys and the senior paralegal team
practice-areas.html    Immigration, each area explained in full
detained.html          Immigration Detainee Representation
other-services.html    Injury, family, estate, criminal, business, real estate
blog.html              Blog index
blog-<slug>.html       One file per article
contact.html           Contact, inquiry form and the four offices
404.html               Not-found page
assets/css/brand.css   Colour, type and spacing tokens — the file to edit to re-skin
assets/css/site.css    Layout and components
assets/js/site.js      Language switch, mobile menu, reveals, form fallback
assets/fonts/          Self-hosted webfonts
assets/img/            The firm's logo files (see BRAND.md) and two document illustrations
BRAND.md               How the identity manual maps onto the site
```

## Before this goes live

Everything below is marked with a `TODO(May & May)` comment in the file named.
Search the pages for `TODO(May & May)` to find them all.

1. **The inquiry form has no endpoint.** `contact.html`'s `<form>` has
   `action="REPLACE_WITH_FORM_ENDPOINT"`, so the form falls back to opening
   the visitor's email client with the answers filled in. The firm has
   accepted that fallback for launch (Dec 2026). To upgrade later, replace
   the action with a form service (Formspree, Netlify Forms, Basin) or the
   host's own handler. The fields post as `name`, `phone`, `email`,
   `preferred_language`, `matter`, `office`, `detained`, `message`.
2. **Attorney bios are as the firm directed** (Dec 2026): education chips
   and an Admissions list on each card — Liam: The Florida Bar, EOIR, and
   the Southern and Middle Districts of Florida; Bill: Kentucky and Indiana
   Bars and EOIR. Any future change: keep the English and Spanish in step.
3. **The blog is held until the attorneys review the drafts** (firm's
   decision, Dec 2026). `blog.html` shows an "articles are in final review"
   notice; the three draft articles (`blog-*.html`) are no longer linked
   from anywhere and carry `<meta name="robots" content="noindex">`. To
   publish: restore the three `post-card` links on `blog.html` (they are in
   git history — the commit that removed them is dated Dec 2026), remove
   the noindex metas, and
   set each article's dates to the real publication day — the stored dates
   (July–August 2026) are placeholders.

Nothing on the site invents a credential, a case result, or a person. The
firm confirmed every results claim as written (Dec 2026), and each one — the
three record-band achievements, the paralegals' "300 successful cases", and
the bond claim on `detained.html` — now carries an asterisk linking to the
"prior results do not guarantee a similar outcome" notice (`#results-note`
on the record bands, `#prior-results` to the footer elsewhere).

4. **Portraits are in for everyone.** Attorney portraits
   (`assets/img/attorney-*.webp`) and senior-paralegal headshots
   (`assets/img/team-*.webp`) all come from photographs the firm supplied,
   cropped to 560×700. Bill May's source photo was small (250px wide), so
   his was upscaled — replace `attorney-bill-may.webp` with a crop from a
   higher-resolution original when one is available. Every card keeps its
   anchor (`attorneys.html#william-may`, `#bill-may`, `#andrea-ussher`,
   `#zuleyma-loggiodice`, `#maritza-paz`, `#omar-diaz`).
5. **The attorney LinkedIn icons point nowhere yet.** Each attorney card
   has a vCard icon (working — `assets/vcard/*.vcf`, update the files when
   direct lines or new details arrive), a LinkedIn icon whose `href="#"`
   placeholder needs the real profile URL (marked `TODO(May & May)` in
   `attorneys.html`), and a Bar Profile pill (Liam: Florida Bar member
   search; Bill: Kentucky Bar public directory).
6. **The AILA badge is year-stamped.** The firm confirmed membership through
   2026 (Dec 2026). AILA's own terms require the year shown to be accurate,
   so replace or remove `badge-aila-2026.webp` when membership lapses or
   renews.

Style note: the firm treats **Labor Certification** as a proper noun in
English copy — keep it capitalized ("PERM Labor Certification", "Labor
Certifications"). Spanish prose keeps ordinary casing ("certificación
laboral") except in navigation labels. Omar Diaz's surname is written
without an accent, at the firm's direction. Doral office hours are
Monday–Friday 10 a.m.–6 p.m. (also in the JSON-LD
`openingHoursSpecification` on every page); all other offices are by
appointment only. `privacy.html` is the privacy policy, linked from every
footer; its effective date must be updated when its substance changes.

## Contact details, and where they come from

| Detail | Value | Source |
|---|---|---|
| Firm number — voice, SMS and WhatsApp | (727) 269-3797 | The firm |
| General email | info@maylaw-firm.com | The firm |
| Miami-Dade (principal) | 2656 NW 97th Ave., Doral, FL 33172 | The firm (Dec 2026) |
| Tampa Bay (by appointment) | 1201 Sixth Ave. W., Bradenton, FL 34205 | Letterhead, ZIP corrected by the firm |
| Indiana (by appointment) | 3815 River Crossing Pkwy., Indianapolis, IN 46240 | Letterhead |
| Kentucky (by appointment) | 411 West Broadway, Frankfort, KY 40601 | Letterhead |

Two details on the letterhead are deliberately **not** published: Liam's
direct line (502-229-7806) and the second Miami line (305-675-6420). Only the
727 number appears anywhere on the site. To change any of this, search the
pages for `727`, for `maylaw-firm.com`, or for the street address.

The letterhead reads 32405 for Bradenton; the firm has corrected that to
34205, which is the code Bradenton actually uses. Worth fixing on the
letterhead too.

The Doral address in use today is 2656 NW 97th Ave., 33172 (the one on the
identity manual's business card), and that is what the site and the
structured data carry. The letterhead's 8200 NW 41st Street, Suite 470,
33166 is the firm's upcoming office: the Miami-Dade office cards on the
home and contact pages show it as "Coming January 2027". When the move
happens, swap the two — search the pages for `2656` and `8200` — and update
the JSON-LD `streetAddress`/`postalCode`, the Google Maps `Directions`
links, and the footers on all twelve pages.

## The WhatsApp bubble

A single fixed affordance in the bottom-right corner of every page, linking to
`https://wa.me/17272693797` — the same firm number, opened in WhatsApp. It
reads "Contact us on WhatsApp now!" in English and
"¡Contáctenos por WhatsApp ahora!" in Spanish, and the label stays visible at
every screen width.

It is drawn in WhatsApp's own green, `#25D366`, so it is recognised at a
glance. The text on it is the brand's dark ink rather than white: white on
that green measures 2:1 and is genuinely hard to read, whereas dark text
measures 8:1 — and dark-on-green is what WhatsApp itself uses. A thin dark
hairline keeps the pill defined against the cream page ground, which the green
alone does not separate from. All of that lives in the `.whatsapp-bubble` rule
in `assets/css/site.css`.

WhatsApp also appears in the "Reach us directly" card on `contact.html`.

## Adding a blog article

Copy an existing `blog-<slug>.html`, rename it, and change the words. Then add
it to `blog.html`'s card list and to `sitemap.xml`. Each article page carries
its own category, date, headline and standfirst in the masthead, and a
"Related reading" strip at the foot that links the others — update those links
in the files you touch so nothing points at a missing article.

Articles are ordinary pages, so the bilingual rule below applies to them too:
write both halves.

## Editing the content

Every page is a standalone HTML file — open it, find the words, change the
words. There is no template to compile.

**Both languages live side by side in the markup:**

```html
<span data-l="en">Request a consultation</span>
<span data-l="es" lang="es">Solicitar una consulta</span>
```

CSS hides whichever language is not active, so the active element keeps its
natural layout and both languages are in the page for search engines to
index. When you add text, add both halves. If you only have English, copy the
English into the Spanish twin rather than leaving it out — a missing twin
shows as a gap when the visitor switches language.

Attributes cannot hold two spans, so `alt` and `aria-label` text is written
as `alt="English" data-alt-en="English" data-alt-es="Español"` and swapped by
`site.js`.

Language is chosen in this order: `?lang=es` in the URL, then the visitor's
previous choice, then the browser's own language, then English. The choice is
remembered in `localStorage`. With JavaScript switched off the site stays in
English and everything else still works.

## Changing the look

Edit `assets/css/brand.css`. Every colour, typeface and spacing step on the
site resolves back to a token in that one file. See `BRAND.md` for how the
tokens correspond to the identity manual, and what to do if the firm licenses
the real Garet, Slate Pro and Californian FB for web use.

## Payments

The "Make a Payment" button appears in the site header, in the mobile menu, in
the footer, and in a callout on the home, practice-areas, detained and contact
pages. All of them point at the firm's LawPay page:

`https://secure.lawpay.com/pages/maymaylawfirmpllc/immigration-payments-spanish`

To change it, search the pages for `secure.lawpay.com`.

## Deploying

Copy the whole folder to the web root. It is all static files.

- **Squarespace** does not host arbitrary HTML, so moving off it means
  pointing the domain somewhere else.
- **Netlify, Cloudflare Pages or Vercel** — connect this repository, leave the
  build command empty and set the publish directory to the repository root.
  All three serve `404.html` automatically.
- **GitHub Pages** — enable Pages on this branch. `.nojekyll` is already
  present so the asset folders are served as-is.
- **Traditional hosting** — upload by FTP. Point the 404 handler at
  `/404.html`.

Whichever host, serve it over HTTPS and keep `www.mayandmay-law.com` as the
canonical hostname — that is what the `<link rel="canonical">` tags,
`sitemap.xml` and `robots.txt` already declare. If the canonical host changes,
search for `www.mayandmay-law.com` and update it.

## Writing style

The copy follows the firm's Clear and Active Legal Writing guide: active
voice, one point per sentence, no Latin, no compound constructions, US
spelling. Statutory terms of art (cancellation of removal, adjustment of
status, labor certification) stay as the law names them. When you edit or add
copy, keep to that style — and keep the Spanish twin in step.

## Checks this build passes

- `npx html-validate *.html` — clean on all twelve pages
- Every internal link and asset reference resolves
- No horizontal scrolling at 390px or 1440px, on any page, in either language
- Every text/background pair meets WCAG AA contrast
- The language switch, the mobile menu and the scroll reveals were exercised
  in a real browser on every page at both widths

## A note on the navigation

Seven items is as many as the header bar holds. It collapses to the hamburger
drawer below 1180px — if you add an eighth item, either shorten some labels or
raise that breakpoint, which appears once in `assets/css/site.css` and once in
`assets/js/site.js` (they must match).
