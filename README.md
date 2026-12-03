# ALE Health website

The health track of Agents' Last Exam: a Home page, the Taxonomy (one zoom through eleven fields, from the planet to a molecule)
and the Team. Static files only, about 5.6 MB.

## Publish

Upload everything in this folder, as it is, to any static host (GitHub Pages, Netlify, Cloudflare Pages, S3, a plain web server),
at the domain root or in a sub-folder. There is no build step and no server code.

- All paths are relative, so the folder can live anywhere.
- Pages are addressed by the part after `#`: `#home` (or nothing), `#taxonomy`, `#team`, and one per field such as `#medical-imaging`.
  They need no redirect or rewrite rules.
- The site loads nothing from other servers: three.js and the fonts are in `vendor/` and `fonts/`. Its only outside link is agents-last-exam.org.
- No cookies, no analytics, no forms.
- Serve over HTTPS. Opening `index.html` straight from disk (file://) does not work, because browsers block module scripts there;
  to look at it locally run `python3 -m http.server` in this folder and open http://localhost:8000/.

## Edit

- Team: the roster is the JSON inside `<script type="application/json" id="teamData">` in `index.html`
  (name `n`, institution `org`, role `lead` / `advisor` / `contributor`, colour group `cat`, `poc` for the point of contact).
- Taxonomy: the fields, areas, directions and years are the JSON inside `<script type="application/json" id="tax">`.
- Contact: Chenwei Wu, chenweiw@umich.edu, linked from the footer, the Team page's Contact section and the point-of-contact badge.

## Contents

- `index.html`: the whole site (markup, styles, scripts and data)
- `assets/`: maps, imagery and textures for the zoom
- `vendor/three/`: three.js 0.170.0 and its post-processing modules (MIT)
- `fonts/`: Cinzel, Cormorant Garamond, IBM Plex Mono, Instrument Sans (SIL Open Font License 1.1)
- `licenses/`: the licences above and the data credits
