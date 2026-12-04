# SGH Academy — redesign preview

**This repository is a preview build for evaluation only. It is not the production academy site.**

- Preview (GitHub Pages): https://zagendypharma.github.io/sgh-academy-redesign-preview/
- Production site (untouched by this repo): https://sgh-academy.web.app/
- Production repository (untouched by this repo): `zagendypharma/sghacad`

## What this is

A single-page static front-end of a proposed redesign for the Sidi Ghazi Model Hospital
staff training academy homepage (أكاديمية المستشفى — مستشفى سيدي غازي النموذجي), built so the
academy owner can open it, try it, and decide later whether to adopt the new look on the
production site. Nothing here is connected to the production site, its Firebase project, or
its deployment pipeline.

The repository is public because GitHub Pages on a free GitHub account only publishes from a
public repository.

## Scope

- Static front-end only: plain HTML, CSS and a small inline script. No backend, no Firebase,
  no authentication wiring, no trainee data.
- Arabic, fully right-to-left, one page.
- All outbound links point at the real pages on https://sgh-academy.web.app/ (training tracks,
  staff login and registration, hand-hygiene and bundle tools, trainee dashboard, certificate
  verification) so the preview can be clicked through end to end.
- Text content is taken from the live academy homepage.
- Images: the academy's own `logo.jpg` and `hospital.jpg` are loaded from their canonical
  public URLs on https://sgh-academy.web.app/assets/ rather than copied into this repository.

## Design

- Visual identity follows the academy's current site: deep teal gradient hero
  (#083f4e → #0b5568 → #0f7a7d), amber primary action (#f0a41c), white header, light page
  background (#f7f9f8), dark teal footer (#083f4e), teal headings (#0b5568).
- Typography: Cairo only, loaded from Google Fonts.
- Design guidance: Google's `gemini-frontend-design` skill
  (repository `google-gemini/demolab`, path `skills/gemini-frontend-design/SKILL.md`,
  Apache-2.0), applied wherever it does not conflict with the site's visual identity.

## Structure

```
index.html          the whole page (styles and the theme/menu script are inline)
```

## Running it locally

Open `index.html` in a browser, or serve the folder with any static file server.
