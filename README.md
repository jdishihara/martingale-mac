# Martingale for Mac

Train a small language model on your Mac. Test it against examples you choose, correct mistakes and keep the version that works best. The included starter runs offline without an account.

## [Download Martingale 0.11.9 for Mac ↓](https://github.com/jdishihara/martingale-mac/releases/download/v0.11.9/Martingale-0.11.9-arm64.dmg)

**Free desktop beta** · Apple silicon (M series) · macOS 14 or later · 746 MB

[Release notes](https://github.com/jdishihara/martingale-mac/releases/tag/v0.11.9) · [SHA-256 checksum](https://github.com/jdishihara/martingale-mac/releases/download/v0.11.9/SHA256SUMS.txt)

The local workspace follows the online dashboard and adds four shortcuts under **On this Mac**. Search **Models**, test a message in **Playground**, or choose one of seven editable datasets in **Templates**. Check memory, disk space and installed training weights in **Hardware**. Choose **Offline settings** to change the appearance or manage connectivity.

**Overview** shows saved results. **Evaluations** lets you inspect cases and **Compare models** checks whether two sets of answers can be compared. **Training runs** lists local training activity. **Usage** shows the local service’s resource use and recent operations.

## Install

1. Check your chip and macOS version in **Apple menu → About This Mac**. Allow about 1.9 GB for the installed app, plus space for training and exports.
2. Open the downloaded `.dmg` file and drag **Martingale** along the arrow to **Applications**. If you want to keep an earlier copy, put the new app in a separate folder inside Applications.
3. Eject the disk image and open Martingale from Applications. The app is signed by Martingale AI, Inc. and notarized by Apple. If macOS blocks it, stop and contact support. Leave security settings on.

## Try it offline

Choose **Run locally** on the Overview screen to ask the included model a question. Check its answers before relying on them.

To train your first model, choose **On this Mac → Train locally → Start with a template → Route office repairs**. Review the examples and test cases, then choose **Train on this Mac**. Open **Versions** to compare results. Try “The sink in the kitchen is leaking under the cabinet” in the Playground.

If an answer is wrong, choose **Wrong: correct it**, save your correction and select **Refine now** in Versions. You can switch back to a tested version at any time.

## Export a trained version

In **Downloads**, select a model and version to see available export formats. You can also open **Versions**, choose a format beside the trained version, then select **Export**. Keep the app open until it shows the saved folder.

- **Safetensors** merges the trained weights into the base. Use the included runner with MLX on Apple silicon.
- **GGUF** saves a single model file for compatible local apps. It supports the included starter and compatible SmolLM2 and dense Qwen3 models.
- **Adapter only** saves the smaller update. You need the matching base to use it.
- **MLX** copies the base and its separate adapter together.

Studio also offers Safetensors, GGUF and PEFT for compatible saved models. Full exports run offline and may need several GB of free space. Keep the files private. Use the instructions in the exported task file and check the results in the target app before relying on them.

The desktop beta starts in Air-gapped mode. The online dashboard is optional and uses a separate account and history. Online activity may use credits.

## Verify the download

In Terminal, run the following command if the file is in Downloads.

```sh
shasum -a 256 ~/Downloads/Martingale-0.11.9-arm64.dmg
```

The SHA-256 should match `db5d007772123fb2b0edde970310c521356561865d904eaf93c9052d8a8b85ce`. If it differs, do not open the file.

## Support

Email [contact@martingale.io](mailto:contact@martingale.io) with the app version, macOS version and the step that failed. Keep documents, model files and credentials private.
