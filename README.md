# Scout releases

Ready-to-flash cards and update packages for **Scout**, the Raspberry Pi show box (Companion, Polaris timers, card station and HDMI outputs on one card). The source code is private. This repo only builds and hosts the releases, so boxes can update themselves without a key.

## New card

1. Open the [latest release](https://github.com/cryder820/scout-releases/releases/latest) and download `scout-image-N.img.xz`.
2. Flash it with Raspberry Pi Imager (**Use custom**, and choose **No** for customisation) or Balena Etcher.
3. Start the box. It names itself `scout-XXXX`. Open `http://scout-XXXX.local/` and rename it in **Box & settings**.

## Updating a box

**Box & settings > Software > Update.** The box downloads the newest release marked Latest, checks it, installs it and restarts. Its name and every setting stay. **Go back to …** puts the previous version back.

The button waits while a card is being copied or a clip is on the judges' TV.

## Publishing (maintainer)

**Actions > Build Scout > Run workflow.**
- **image** on: also builds the flashable card (about 40 minutes).
- **image** off: builds the update package only (a few minutes).

The result is a pre-release, which boxes don't offer. To use it:
1. Test it on one box: `sudo scout-update image-N`.
2. Mark it **Latest** on its release page. Every box then offers it.
