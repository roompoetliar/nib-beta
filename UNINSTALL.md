# Uninstall Nib

**Public Beta 0.17.0 · Build 1703 · Adobe Illustrator 2027 for macOS**

Removing Nib affects every user of this Mac. The uninstaller preserves your documents, artwork and custom presets. It also leaves the activation record in your macOS Keychain. Reinstalling does not restart the trial.

## Prepare your artwork

Keep a backup of the original Illustrator document. If you need editable outlines without Nib, do this **before** removing the plug-in.

1. Select a live Nib object and open **Window → Nib**.
2. Click **Expand copy**. Check the resulting vector outlines and keep the live original for future revisions.
3. Save the outlines in a separate document if you need a plug-in-independent file. Repeat for other objects as needed.

**Expand copy** remains available after trial expiration while Nib is installed. Uninstalling does not automatically convert live objects.

## Remove the plug-in

1. Save your work and quit Illustrator with **Command–Q**. Make sure other users have also closed Illustrator.
2. Open the extracted Nib release folder. Double-click **Uninstall Nib.app**. Finder may hide the `.app` extension.
3. If macOS cannot verify the app, choose **Done**. The uninstaller is ad hoc signed and has not been notarized by Apple. The installer’s security exception does not cover this separate app.
4. Only if you trust the original download, open **System Settings → Privacy & Security → Security**. Confirm the blocked item is **Uninstall Nib.app**, then choose **Open Anyway** if offered. Review the confirmation and authenticate if prompted. Stop if macOS reports malware or damage. See [Apple’s guidance](https://support.apple.com/en-us/102445).
5. Check that the dialog identifies **Version 0.17.0 · Build 1703** and **Adobe Illustrator 2027**. Choose **Cancel** to leave Nib installed or **Uninstall** to remove it.
6. Approve the administrator prompt in macOS. Wait for **Nib has been uninstalled** and click **Done**.

The success dialog shows a temporary backup location. Keep your own document backups separately.

## Verify removal

In Finder, choose **Go → Go to Folder…** and enter the following path.

```text
/Applications/Adobe Illustrator 2027/Plug-ins.localized/
```

Confirm that `Nib.aip` is gone. The uninstaller also removes the Nib installer receipt. If removal fails, keep the error message and the temporary backup path if shown. Leave other plug-ins in the folder untouched.

To restore live editing during an active trial, [reinstall Nib](INSTALL.md), reopen Illustrator, and check **Trial Status...** in the Nib panel menu. The original expiration date should remain unchanged.

[Back to Nib](README.md)
