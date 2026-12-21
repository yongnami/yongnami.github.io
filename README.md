# Yongnam Jung — Academic Website

A lightweight Jekyll site that GitHub Pages builds automatically. No extra tools needed.

## How to edit (all from the GitHub website)

| What | File |
|---|---|
| Name, title, email, Google Scholar, photo, CV PDF | `_config.yml` |
| About page text & research interests | `index.md` |
| Publications (journals, proceedings, presentations) | `_data/publications.yml` |
| Research projects | `_data/research.yml` |
| Teaching | `teaching.md` |
| Position (education, experience) | `position.md` |
| Colors / fonts | `assets/css/main.css` |

To add a paper, open `_data/publications.yml`, click the pencil icon, copy one entry,
paste it at the top of the right list, edit, and commit. The site updates in about a minute.

Profile photo: upload a square image to `assets/img/profile.jpg`, then set
`photo: /assets/img/profile.jpg` in `_config.yml`.

## Publish on GitHub Pages
1. Create a **public** repository named `<your-username>.github.io`.
2. Upload all files in this folder (Add file → Upload files) and commit.
3. Settings → Pages → Source: *Deploy from a branch*, Branch: `main` / root → Save.
4. Visit `https://<your-username>.github.io` after a minute or two.

Custom domain (optional): buy a domain, then Settings → Pages → Custom domain.

## Preview locally (optional)
```
bundle install
bundle exec jekyll serve
```
