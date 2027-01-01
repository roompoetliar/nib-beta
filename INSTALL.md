# Install Nib

**Public Beta 0.17.0 · Build 1703 · Adobe Illustrator 2027 for macOS**

Save your work and quit Illustrator with **Command–Q**. Installation applies to all users of this Mac and requires administrator approval.

## Before you begin

- You need Illustrator 2027 (31.x) in its standard location under `/Applications/Adobe Illustrator 2027/`. The installer checks for it on the startup disk.
- The plug-in includes Apple silicon and Intel binaries. We tested installation and use on Apple silicon running macOS 26.6.2. Intel runtime testing is pending.
- Back up important artwork before using the beta.
- **Installing Nib and launching Illustrator alone do not start the 90-day trial.** Opening the Nib panel from the Window menu can start it.

## Check your download

Use the macOS Public Beta ZIP from the Nib release. Extract it in Finder. Keep **Uninstall Nib.app** for later. The installer is the file ending in `.pkg`.

For build 1703, you can check the installer in Terminal. Type `shasum -a 256` followed by a space, drag the extracted installer into Terminal, then press Return. Compare the first 64 characters with this installer SHA-256 value.

```text
47c84e8cee5c4bd9e61fba16903e0604141abfe7d66db5d5c56479efad21390d
```

This value applies only to the extracted build 1703 package. Stop if it differs. A match confirms the package bytes match this build. It does not establish developer identity or guarantee safety.

## If macOS blocks the installer

The package is unsigned. The plug-in and uninstaller have ad hoc signatures. Apple has not notarized this beta. In our Safari download test, macOS blocked the installer and uninstaller on first open.

If macOS says it cannot verify the installer, choose **Done**. Continue only if you trust the source and have verified the download. If macOS reports malware, damage or a revoked certificate, stop.

1. Open **System Settings → Privacy & Security** and scroll to **Security**.
2. Check that the blocked item is the Nib installer. Choose **Open Anyway** if available.
3. Review the filename again, then confirm **Open Anyway** or **Open** and authenticate if prompted.

This creates an exception for that item. Leave your system-wide security settings unchanged. If the option is unavailable on a managed Mac, contact your administrator.

[Apple’s guidance on opening downloaded software](https://support.apple.com/en-us/102445)

## Run the installer

1. Double-click the extracted `.pkg` if the installer window is not already open.
2. Check that the introduction says **Version 0.17.0 · Public Beta**. Click **Continue**.
3. Read the license. If you accept it, click **Continue → Agree**.
4. If asked, choose **Install for all users of this computer**. Continue to **Installation Type**.
5. Click **Install** and approve the macOS administrator prompt.
6. When the summary confirms success, click **Close**. Choose **Keep** if you want to retain the installer.

Nib installs at `/Applications/Adobe Illustrator 2027/Plug-ins.localized/Nib.aip`.

## Start using Nib

When you are ready to begin the trial, launch Illustrator and choose **Window → Nib**. Open the panel menu and select **Trial Status...** to see your dates.

Your trial begins when Nib first records activation in your macOS Keychain. Using the Nib Tool on the canvas, editing through the panel, or running a Nib command can also trigger activation. Reinstalling does not grant a new trial.

If the panel is missing, confirm you launched Illustrator 2027 and fully quit and reopened it after installation. If activation is unavailable, record the exact message for a bug report. Never share passwords or Keychain contents.

[Uninstall Nib](UNINSTALL.md) · [Back to Nib](README.md)
