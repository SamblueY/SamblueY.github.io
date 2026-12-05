# Senlan Yao — academic homepage

Plain HTML/CSS. No build step. Layout follows the Jon Barron academic template.
Live at **https://sambluey.github.io/**.

## What to edit

| To change… | Edit |
|---|---|
| Bio, publications, projects, education, experience, honors | `index.html`. Each section starts with a numbered `<!-- ===== -->` comment. |
| Colors, fonts, spacing | `stylesheet.css`. The `:root` variables are at the top. |
| Profile photo | `images/profile.jpg` (shown uncropped, ~600 px wide). |
| Paper / project thumbnails | `images/*.jpg`, 480×480 (shown at 160×160). |
| Looping video thumbnails | `videos/*_loop.mp4` (H.264, square, a few seconds, muted) with a poster image in `images/`. |
| Full videos | `videos/*.mp4`. Keep each file well under GitHub's 100 MB limit. |
| Education/Experience logos | `images/logos/` |
| CV | `data/Senlan_Yao_CV.pdf` |
| Tab icon | `images/favicon/` |

- **Add a paper:** copy the commented `<div class="pub">` block under Research.
- **Preview locally:** open `index.html` in a browser, or use the VS Code *Live Preview* extension.
- **Publish:** commit and push to `main`; GitHub Pages updates within a minute or two.
