# AI Masters Academy website

A static website (no server needed): a home page plus one SEO-ready page for every course.

```
index.html                     Home page
courses/<course>.html          One page per course (generated)
assets/site.css, common.js     Shared styles and scripts
data/courses.json              ALL course content lives here
data/icons.json, site.json     Technology icons, phone, email and domain
build.py                       Rebuilds the course pages from data/
robots.txt, sitemap.xml, llms.txt   For search engines and AI search tools
```

## Go live
The site address is already set to `https://aimastersacademy.web-grafix.in` in every file.

1. In your hosting panel, create the subdomain `aimastersacademy.web-grafix.in` (its document root is a folder such as
   `public_html/aimastersacademy`). Point the subdomain's DNS to your server if it is not already set up.
2. Upload the contents of this folder into that document root: `index.html`, `courses/`, `assets/`, `robots.txt`,
   `sitemap.xml` and `llms.txt`. `data/`, `build.py` and `README.md` are optional.
3. Open https://aimastersacademy.web-grafix.in/ and check the menu and course pages. Install the free SSL certificate for the
   subdomain so the https address works.
4. Check https://aimastersacademy.web-grafix.in/robots.txt and https://aimastersacademy.web-grafix.in/sitemap.xml open.
5. Add the subdomain to Google Search Console and Bing Webmaster Tools and submit
   `https://aimastersacademy.web-grafix.in/sitemap.xml`.
6. Check the structured data at https://validator.schema.org and https://search.google.com/test/rich-results

To use a different address later, change `domain` in `data/site.json`, run `python build.py`, and replace the old address in
`index.html`, `robots.txt`, `sitemap.xml` and `llms.txt`.

## Add or change course content
1. Edit `data/courses.json` (needs Python 3.8 or newer, no extra packages).
2. Run `python build.py`. The files in `courses/` are rewritten.
3. Upload the changed files.

Fields you can edit for each course: `summary`, `overview` (optional longer text), `who_for`, `tools`, `roles`,
`modules` (title, weeks, topics, project), `registered`, `modes`.

Each course page shows 11 FAQs generated from your course data, in two columns with a search box. Extra sections and FAQs (shown on the page, and the FAQs are added to the structured data):
```json
"extra_sections": [{"id": "fees", "title": "Fees and batches", "html": "<p>Your text or HTML here.</p>"}],
"faqs": [{"q": "Is there a demo class?", "a": "Yes, message us on WhatsApp to book one."}]
```
Tools need an icon in `data/icons.json` (a tool without an icon simply shows no icon).

## Add a new course
Add an entry to `data/courses.json` (copy an existing one, give it a new `slug`) and run `python build.py`.
Then add the course to the arrays near the top of the script in `index.html` (COURSES, SD, REG, TILE) and to the
static card list and JSON-LD in the page head, so it shows on the home page and in the menu. The home page FAQs are plain HTML in `index.html` (section `#faq`); keep them in step with the FAQPage block in the page head.

## Notes
- Update `lastmod` in `sitemap.xml` when content changes.
- Add a 1200x630 share image and a logo, then add `og:image` and `logo` to the page heads.
- The "registered students" numbers are placeholders. Replace them with real figures.

