# Spotlight-WAM Project Page

This branch contains the [Spotlight-WAM project website](https://gtk-lab-sw.github.io/SpotlightWAM/) for the paper **"Spotlight-WAM: Interaction Grounding for Few-Shot Robot Manipulation"**. Research code and reproduction instructions will be released on the `main` branch.

The page is in English and Chinese: use the switch in its top right corner, or open the [Chinese version](https://gtk-lab-sw.github.io/SpotlightWAM/#zh) directly.

## Local Preview

No build step is required. Open `index.html` directly, or run the following command from the branch root:

```bash
python3 -m http.server 4174 --bind 127.0.0.1
```

Then open [http://127.0.0.1:4174/](http://127.0.0.1:4174/).

## Deployment

GitHub Pages deploys from this branch. Pushes to `project-page` trigger the built-in "pages build and deployment" job, which publishes `index.html` and `assets/`.

`index.html` is a generated file that holds both languages and the data of its charts. Changes are made in its source and the file is generated again, not edited here.
