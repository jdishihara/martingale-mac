# Martingale for Mac

Train a small language model on your Mac. Test it against examples you choose, correct mistakes and keep the version that works best. The included starter runs offline without an account.

## [Download Martingale 0.11.6 for Mac ↓](https://github.com/jdishihara/martingale-mac/releases/download/v0.11.6-r2/Martingale-0.11.6-r2-arm64.dmg)

**Free desktop beta** · Apple silicon (M series) · macOS 14 or later · 746 MB

[Release notes](https://github.com/jdishihara/martingale-mac/releases/tag/v0.11.6-r2) · [SHA-256 checksum](https://github.com/jdishihara/martingale-mac/releases/download/v0.11.6-r2/SHA256SUMS.txt)

This installer adds a drag-to-Applications guide. If you already have Martingale 0.11.6, you can keep using it.

## Install

1. Check your chip and macOS version in **Apple menu → About This Mac**. Allow about 1.9 GB for the installed app, plus space for training and exports.
2. Open the downloaded `.dmg` file and drag **Martingale** along the arrow to **Applications**. If you want to keep an earlier copy, put the new app in a separate folder inside Applications.
3. Eject the disk image and open Martingale from Applications. The app is signed by Martingale AI, Inc. and notarized by Apple. If macOS blocks it, stop and contact support. Leave security settings on.

## Try it offline

Choose **Run locally** on the Overview screen to ask the included model a question. Check its answers before relying on them.

To train your first model, choose **On this Mac → Train locally → Start with a template → Route office repairs**. Review the examples and test cases, then choose **Train on this Mac**. Open **Versions** to compare results. Try “The sink in the kitchen is leaking under the cabinet” in the Playground.

If an answer is wrong, choose **Wrong: correct it**, save your correction and select **Refine now** in Versions. You can switch back to a tested version or use **Export MLX** to save a copy.

The desktop beta starts in Air-gapped mode. The online dashboard is optional and uses a separate account and history. Online activity may use credits.

## Verify the download

In Terminal, run the following command if the file is in Downloads.

```sh
shasum -a 256 ~/Downloads/Martingale-0.11.6-r2-arm64.dmg
```

The SHA-256 should match `18fcced1cd84c8e5bd1b596b9a9e289b4233f4d4c03b4d0bacdcbb4e97753ac6`. If it differs, do not open the file.

## Support

Email [contact@martingale.io](mailto:contact@martingale.io) with the app version, macOS version and the step that failed. Keep documents, model files and credentials private.
