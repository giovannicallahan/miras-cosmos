# Mira’s Cosmos

This repository publishes [mirascosmos.space](https://mirascosmos.space/). The v5.0 game source and tests live in [vector-guild](https://github.com/giovannicallahan/vector-guild).

## Publish a release

1. Test the game and publish the source commit in `vector-guild`.
2. Set the checkout `ref` in [pages.yml](.github/workflows/pages.yml) to that commit’s full SHA. Merge to `main` to publish. The workflow checks the offline file list and deploys only `game/` at the site root.
3. Check the deployment, first launch, saved progress, and offline reopening. To roll back, restore the previous source SHA on `main`. To retry, run the workflow on `main`.

Use GitHub Actions as the Pages source. Configure the custom domain and HTTPS in this repository’s Pages settings. The deployment uses GitHub’s short-lived credentials and requires no secrets.

Keep the [original game address](https://giovannicallahan.github.io/vector-guild/) available for returning players. Browser saves belong to the address where they were created. Players can use **Back up or restore save** to copy progress between sites. Keep the original save until the new copy is verified.
