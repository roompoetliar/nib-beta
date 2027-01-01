# Nib

**Calligraphic strokes for Adobe Illustrator**

Shape a whole letter with one nib, then fine-tune a single curve. Nib keeps the underlying path editable as you adjust the width, height, and angle of the nib.

**Public Beta 0.17.0** · Build 1703 · Illustrator 2027 for macOS · 90-day trial

**[Download Nib for macOS (Nib-0.17.0-Public-Beta-1703-macOS-Universal.zip)](https://github.com/roompoetliar/nib-beta/releases/download/v0.17.0-beta.1703/Nib-0.17.0-Public-Beta-1703-macOS-Universal.zip)** · [SHA-256](https://github.com/roompoetliar/nib-beta/releases/download/v0.17.0-beta.1703/Nib-0.17.0-Public-Beta-1703-macOS-Universal.zip.sha256)

**Before opening** — The installer is unsigned and this beta is not notarized. Read the [installation guide](INSTALL.md) first.

[Uninstall](UNINSTALL.md) · [License](LICENSE.md) · [Known issues](KNOWN-ISSUES.md) · [Changelog](CHANGELOG.md)

## One path, two ways to shape it

Take the lower curve of a **5**. You want a broad sweep through the bowl and a lighter touch at the tip. Keep the path in place and change how the nib meets it.

| Control | Try it on the 5 |
| --- | --- |
| **Global** | Choose the Broad preset. Rotate the nib to change the contrast across the whole stroke. |
| **Anchor** | Select the anchor at the tip. Reduce the nib width there to narrow the terminal. |
| **Inherit** | Return that anchor to the global settings to compare the two versions. |

## From sketch to outlines

1. Open **Window → Nib** in Illustrator 2027. Select a live Nib object to see its controls.
2. Start with **Round**, **Broad**, **Flat**, or **Italic**. Adjust the nib and save a custom preset to reuse across letters.
3. Switch between **Construction** and **Solid** to inspect the stroke and judge the finished silhouette.
4. Choose **Expand copy** to make editable vector outlines. The live original stays available for revisions.

## Before you install

- **Requirements** — Adobe Illustrator 2027 (31.x) on macOS. The universal plug-in includes Apple silicon and Intel builds. Runtime testing so far covers Apple silicon on macOS 26.6.2. Intel testing is pending.
- **macOS security** — The installer package is unsigned. The plug-in and uninstaller are ad hoc signed. This beta is not notarized by Apple. Gatekeeper blocked both the installer and uninstaller in our download test.
- **Beta precautions** — Back up important artwork before testing. Keep a live original when preparing outlines for handoff.

## How the trial works

Your 90 days start when Nib first successfully saves an activation record in your macOS Keychain. Opening the panel from the Window menu, using the Nib Tool on the canvas, editing through the panel, or running a Nib command can start the trial. Installing Nib or launching Illustrator alone does not start it.

Open the Nib panel menu and choose **Trial Status...** to see your activation date, expiration date, and remaining days. Reinstalling Nib does not restart the trial.

After expiration, you can still view existing Nib artwork and use **Expand copy**. Creating and editing live Nib objects is disabled.

## Artwork and licensing

You can use Nib during the trial for personal, commercial, and client work. You retain your rights to your artwork. No attribution is required. The beta license does not permit redistribution of the plug-in or include a future paid license.

## Feedback

If a stroke looks different from what you expected, include a close-up of the path and the result, the steps to reproduce it, your Illustrator and macOS versions, and whether your Mac uses Apple silicon or Intel. Please remove confidential client artwork before sharing.

---

Designed and developed by **Rahmad Kurniawan** · [roompoetliar studio](https://roompoetliar.com) · Yogyakarta, Indonesia
