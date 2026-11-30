# Fill to lines for LightBurn

A static, client-side web tool that turns LightBurn fill layers into line layers: one centred line per narrow strip, spacing set by your kerf, ordered to keep the head moving.

## Run locally

Open `index.html` in a browser. The page is a single file with no build step.

## Publish with GitHub Pages

The GitHub Actions workflow deploys `index.html` to GitHub Pages on every push to `main`. It can also be run manually from the Actions tab.

In the repository settings, choose **Settings → Pages → Build and deployment → Source → GitHub Actions**. The expected site URL is:

https://nicholas-a11y.github.io/Fill2Line/
