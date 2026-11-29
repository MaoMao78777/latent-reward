# Reusable Latent Reward Interfaces for Diffusion Alignment — Project Page

A responsive, static GitHub Pages website for the paper **Reusable Latent Reward Interfaces for Diffusion Alignment**.

## Publish with GitHub Pages

1. Create a GitHub repository for the project page (for example, `latent-reward-interface`).
2. Upload **all files and folders in this directory** to the repository root. Keep `index.html`, `styles.css`, `script.js`, `paper.pdf`, and `assets/` together.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to finish deploying. The published URL will appear in the Pages settings panel.

The site uses relative asset paths, so it works both as a user site and as a project site (for example, `https://USERNAME.github.io/REPOSITORY/`). No build step, package manager, or Jekyll configuration is required.

## Local preview

Open `index.html` in a browser. For a more realistic local preview, run a static server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Included files

- `index.html` — page content and structure
- `styles.css` — responsive visual design
- `script.js` — mobile navigation, scroll reveals, and BibTeX copy interaction
- `paper.pdf` — compiled paper with appendix
- `assets/` — figures extracted from the paper
- `favicon.svg` — project favicon

## Before publishing

- Confirm the author list, affiliations, and paper metadata are final.
- If you later release source code, add a Code button in the hero and link it to the public repository.
- If the official paper URL or DOI becomes available, you can add it beside the Paper link in `index.html`.

All text and numerical results on the page are based on the supplied LaTeX source and figures. The project page intentionally does not invent an external code repository, DOI, or paper URL.
