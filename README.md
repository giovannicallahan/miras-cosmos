# Mira’s Cosmos

This repository publishes [mirascosmos.space](https://mirascosmos.space/). The game source and tests live in [vector-guild](https://github.com/giovannicallahan/vector-guild).

## Publish a release

1. Test the game and publish the source commit in `vector-guild`.
2. Set the checkout `ref` in [pages.yml](.github/workflows/pages.yml) to that commit’s full SHA. Merge to `main` to publish. The workflow checks the offline file list and publishes the player files from `game/` at the site root. It keeps the entire offline set, including every STEM film and narration, and omits developer previews. The classic on-demand briefings stream from the [original voice directory](https://giovannicallahan.github.io/vector-guild/voice/). Verify its Git tree matches `game/voice` before updating these recordings.
3. Check the deployment, first launch, saved progress, and offline reopening. To roll back, restore the previous workflow and source SHA together on `main`. To retry, run the workflow on `main`.

Use GitHub Actions as the Pages source. Configure the custom domain and HTTPS in this repository’s Pages settings. The deployment uses GitHub’s short-lived credentials and requires no secrets.

Keep the [original game address](https://giovannicallahan.github.io/vector-guild/) available for returning players. Browser saves belong to the address where they were created. Players can use **Back up or restore save** to copy progress between sites. Keep the original save until the new copy is verified.
