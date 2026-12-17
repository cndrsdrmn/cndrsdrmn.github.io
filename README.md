<h1 align="center">cndrsdrmn.github.io</h1>

<p align="center">
  <strong>My portfolio and CV: a backend developer in Go and PHP/Laravel, open to remote roles.</strong>
</p>

<p align="center">
  <a href="https://cndrsdrmn.github.io"><img src="https://img.shields.io/badge/site-cndrsdrmn.github.io-2ea44f.svg" alt="Site: cndrsdrmn.github.io"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://jekyllrb.com"><img src="https://img.shields.io/badge/Jekyll-GitHub%20Pages-CC0000.svg" alt="Jekyll on GitHub Pages"></a>
  <img src="https://img.shields.io/badge/JavaScript-no%20framework-555.svg" alt="No JavaScript framework">
</p>

<p align="center">
  <a href="#about">About</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#editing-the-content">Editing</a> ·
  <a href="#certifications">Certifications</a> ·
  <a href="#running-it-locally">Running locally</a> ·
  <a href="#the-contact-form">Contact form</a> ·
  <a href="#license">License</a>
</p>

## About

The site a recruiter or hiring manager lands on from my CV, LinkedIn or GitHub: who I am, where I have worked, what I
build, and how to reach me, on one page.

- **One page, in order of what a reader asks**: who I am, experience, projects, certifications, stack, then contact.
- **Content in data files**: experience, projects and skills are YAML, so updating the CV never means editing HTML.
- **A real contact form**: messages arrive in my inbox, with a spam check that most visitors never see.
- **CV download**: a two-page, ATS-friendly PDF that follows the site.
- **Light on the browser**: plain HTML and CSS, a little JavaScript for the header, the timeline and the form, no build step.
- **Accessible**: keyboard focus, reduced motion respected, readable from a phone to a wide screen.

## How it works

```mermaid
flowchart LR
    D["_data/*.yml<br/>_config.yml"] --> J["Jekyll<br/>(GitHub Pages)"]
    L["_layouts, index.html<br/>assets/"] --> J
    J -->|push to master| S[cndrsdrmn.github.io]
    S -->|contact form| T[Turnstile spam check]
    T --> W[Webhook] --> E[My inbox]
```

GitHub Pages builds the site from `master` with the same Jekyll and plugins as the `github-pages` gem
(`jekyll-seo-tag` for the page's metadata and `jekyll-sitemap`), so a push is a deploy.

## Editing the content

Most changes are in data files, not HTML:

| What | File |
|---|---|
| Name, role, location, email, links, the "open to remote roles" line | `_config.yml` |
| Experience | `_data/experience.yml` |
| Projects, the featured one and the rest | `_data/projects.yml` |
| Stack, one row of badges per group | `_data/skills.yml` |
| Certifications, each card's image in `assets/img/certificates/` | `_data/certifications.yml` |
| CV download | `assets/files/Candra_Sudirman_CV.pdf` |
| Page structure and script | `index.html`, `_layouts/default.html` |
| Styles | `assets/css/site.css` |
| Contact form webhook and Turnstile sitekey | `_config.yml` (`contact_form`) |

Each project's summary should stay within three lines on a phone. Set `open_to_work: false` in `_config.yml` to hide
the "open to remote roles" line.

## Certifications

The Certifications section shows one card per entry in `_data/certifications.yml`: the certificate's image, its name,
issuer and date. Clicking a card opens a larger view of the certificate with a "Verify on HackerRank" button, which
opens its page on HackerRank, where anyone can verify it. Without JavaScript the card links to that page directly.

| Certificate | Earned | Verify |
|---|---|---|
| Software Engineer | 15 Oct 2025 | [527c974544ed](https://www.hackerrank.com/certificates/527c974544ed) |
| REST API (Intermediate) | 15 Oct 2025 | [b4aa02e5f15c](https://www.hackerrank.com/certificates/b4aa02e5f15c) |
| SQL (Advanced) | 16 Oct 2025 | [34e9a2c60faf](https://www.hackerrank.com/certificates/34e9a2c60faf) |
| SQL (Intermediate) | 15 Oct 2025 | [20b13d2f155f](https://www.hackerrank.com/certificates/20b13d2f155f) |

To add one, fetch HackerRank's image of it, trim its white side margins, and save it full size for the larger view and
at 560 px wide for the card (on macOS):

```bash
id=<certificate id>
curl -sL -o "/tmp/$id.jpg" "https://downloads.hackerrank.com/certificates/$id"
sips --cropOffset 0 172 -c 600 804 "/tmp/$id.jpg" --out /tmp/crop.jpg
sips -s format jpeg -s formatOptions 75 /tmp/crop.jpg --out "assets/img/certificates/$id-full.jpg"
sips -Z 560 /tmp/crop.jpg --out /tmp/small.jpg
sips -s format jpeg -s formatOptions 70 /tmp/small.jpg --out "assets/img/certificates/$id.jpg"
```

Then add its `name`, `issuer`, `date`, `url`, `image` and `image_full` to `_data/certifications.yml`, and to the CV. The cards use
images rather than HackerRank's `/certificates/iframe/<id>` embed, which loads HackerRank's whole page (cookie banner,
navigation and trackers) instead of the certificate.

## Running it locally

GitHub Pages' Jekyll needs Ruby older than 4, so preview it in Docker:

```bash
docker run -d --name cndrsdrmn-site -p 4000:4000 -v "$PWD":/site -v cndrsdrmn-site-gems:/usr/local/bundle -w /site ruby:3.3 \
  bash -c 'bundle install --quiet && bundle exec jekyll serve --host 0.0.0.0 --force_polling'
```

Then open http://localhost:4000. Pages reload as files change; changes to `_config.yml` need
`docker restart cndrsdrmn-site`.

## The contact form

The form (name, email, company, message) posts to a webhook on my own server, which checks the
[Cloudflare Turnstile](https://www.cloudflare.com/products/turnstile/) token, sends the message to my inbox with
reply-to set to the visitor, and answers with JSON the page shows as a status line. A hidden honeypot field turns away
simple bots before anything is sent.

Both values in `contact_form` are public by design: the webhook path ships in the page, and a Turnstile sitekey is
meant to be. While `turnstile_sitekey` is empty, "Send message" opens the visitor's mail app with the message filled
in instead, so the site works without the webhook.

## License

The code is open-source software licensed under the [MIT license](LICENSE). The CV, text and project descriptions are
my own and not covered by it.
