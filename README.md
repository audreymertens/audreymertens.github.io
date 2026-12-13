# Audrey Mertens — GitHub Pages reconstruction

## Publish (no terminal)
1. Unzip the downloaded archive. Open the extracted folder.
2. In your existing GitHub repository, select Code > Add file > Upload files.
3. Drag the **contents** of this folder, not the enclosing folder, into GitHub. Include the `images` and `data` folders. Commit to `main`. If `.nojekyll` is hidden on Mac, press Cmd+Shift+. to show hidden files, or create it directly in GitHub as an empty file. This file is optional for this package.
4. Settings > Pages > Deploy from a branch > main > / (root) > Save. If already configured, leave it unchanged.
5. Actions > check the Pages deployment, then Settings > Pages > Visit site.

## What was recovered / reconstructed
- `index.html`: text and structure from the user's Canva HTML export, stripped of proprietary runtime. Minor accessibility and image placeholder adaptations only. Axis order retained: Design, Low-Tech, Reuse (the order in the latest export).
- `style.css` and `site.js`: newly reconstructed from the HTML classes, comments, supplied palette and font links. Not the original CSS or JS. The public Canva site's rendered content could not be retrieved here, so pixel-level fidelity cannot be verified.
- Six remaining pages: reconstructed drafts based on the earlier website brief and the supplied homepage. Review wording against your live Canva pages before public launch. No claim that these are the exact original pages.
- Original images are unavailable. Upload the four files listed in `images/README.txt`; labelled placeholders automatically disappear when the images exist. No fake photographs used.
- Publications: the real ORBi, ORCID and Scholar links come from your supplied HTML. Local filters read `data/publications.json`. The list starts empty; ORBi automation is NOT configured. The REST endpoint and schema must be obtained and tested first.
- External fonts are optional; system fonts are used when they cannot load.
- No CV was supplied. No download link is invented.

## Editing
All pages are ordinary HTML. Colours and typography live in `style.css`; navigation and footer are repeated across HTML files. Add original images using the exact filenames. To add local publications, populate the `publications` array in `data/publications.json` with records containing `title`, `authors` (array), `year`, `venue`, `type`, `doi` (optional), `orbi` (optional HTTPS URL). Update `updated` when refreshed.

## For an exact migration instead of a reconstruction
From Chrome, open the live Canva site and each page. Use File > Save Page As > Webpage, Complete. Keep each saved HTML file with its accompanying assets folder, zip them together and share the archive. For a dynamic site this may not capture every interaction; screenshots and source exports of CSS/JS are useful too. A saved page might still need runtime removal and image recovery. Do not send private credentials or cookies.
