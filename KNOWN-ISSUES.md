# Known issues and compatibility

## Nib 0.17.0 · Public Beta · Build 1703

### macOS may block the installer and uninstaller

The installer package is unsigned. The plug-in and uninstaller use ad hoc signatures. Apple has not notarized this build. In our Safari download test, Gatekeeper blocked both the installer and the uninstaller on first open.

Review the [installation guide](INSTALL.md) or [uninstallation guide](UNINSTALL.md) before proceeding. Stop if the package checksum differs or macOS reports damage or malware.

### Supported setup and testing limits

- The installer expects Illustrator 2027 (31.x) in its standard Applications folder on the startup disk. It installs for all users.
- We tested the plug-in on Apple silicon with macOS 26.6.2. We verified the Intel binary is present. Testing on Intel hardware is still pending.
- The trial expiration workflow was tested with a simulated expired session. The public build was tested with an active trial, including restart, uninstall, and reinstall.

### Before sharing artwork

Keep the original Illustrator document. For collaborators who do not have Nib, use **Expand copy** and save the resulting outlines in a separate document. Removing the plug-in does not convert live objects automatically.

### Reporting an issue

Include your macOS and Illustrator versions, Mac processor, Nib build, and the shortest steps that reproduce the problem. Describe what you expected and what happened. Remove client artwork and private information from screenshots.

[Back to Nib](README.md) · [Changelog](CHANGELOG.md)
