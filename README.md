# Muhibulla Mahbub (SAM): Personal Website

Official personal website of Muhibulla Mahbub (SAM), based in Dhaka, Bangladesh,
featuring creative interests, coding experiments, personal projects and writing.

**Live website: https://muhibullamahbub.github.io/sam/**

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `about.html` | About |
| `contact.html` | Contact |

## Structure

```
.
├── index.html
├── about.html
├── contact.html
├── *.svg          # logos, favicon and profile picture
├── loading.js     # loading screen (animation + hide logic), loaded by every page
├── robots.txt
├── sitemap.xml
├── README.md
└── LICENSE
```

## Run locally

Run `python3 -m http.server 8000` and visit http://localhost:8000
(Home links point to `./`, so use a local server instead of opening the file directly.)

## Publish on GitHub Pages

1. Push all files to a GitHub repository (keep `index.html` in the root).
2. Settings → Secrets and variables → Actions → add `SCRIPT_URL`.
3. Settings → Pages → Source → **GitHub Actions**.
4. The site goes live at `https://<username>.github.io/<repository>/`.

## Editing

Each page keeps its text, links and images in a `CONFIG` object near the top of its `<script>`.

## License

All rights reserved. See [LICENSE](LICENSE).
