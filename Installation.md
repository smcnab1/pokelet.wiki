# Install Pokelet

Pokelet supports **macOS 14 Sonoma and later** and is distributed as a universal app for Apple silicon and Intel Macs. A universal build does not guarantee that every macOS and hardware combination has been tested; consult the release notes for current coverage.

## 1. Download

Get the installer from [official GitHub Releases](https://github.com/smcnab1/pokelet/releases) or use the [Pokelet website](https://smcnab1.github.io/pokelet/).

Choose the latest suitable release. Read its notes, including known issues and signing or notarisation status.

## 2. Check the file

If the release includes a checksum or detached signature, follow [Verify a download](https://github.com/smcnab1/pokelet/wiki/Verifying-Downloads) before opening it. The [repository's verification guide](https://github.com/smcnab1/pokelet/blob/main/docs/VERIFYING_RELEASES.md) provides further detail.

## 3. Install

1. Open the downloaded `.dmg` file.
2. Drag **Pokelet** into the **Applications** folder shown in the installer.
3. Eject the mounted disk image.
4. Open **Pokelet** from Applications.

If macOS blocks an unnotarised build, follow the individual-app guidance in [Apple's instructions](https://support.apple.com/102445), but only after verifying the release and deciding you trust it. Do **not** disable Gatekeeper system-wide. If macOS reports that the app is damaged or contains malware, stop rather than bypassing the warning.

## 4. First launch

Pokelet places a hand icon in the menu bar. Choose **Enable Pointer**. Choose **Open Pokelet Studio** to select a character and adjust settings.

Continue with [First launch](https://github.com/smcnab1/pokelet/wiki/Getting-Started).

## Update an existing installation

Public releases, including Beta 3, use manual updates. Download and verify the new installer, quit Pokelet, then follow the installation steps above to replace the copy in Applications. Your saved settings and shortcut carry over.

Automatic checks and in-app installation will require a signed build configured for Sparkle updates. See [Update Pokelet](https://github.com/smcnab1/pokelet/wiki/Updates) for where to check for new versions and read release notes.

## Uninstall

1. Optionally open **Pokelet Studio → General → Reset Settings…** to clear stored settings, imported audio and its login item.
2. Quit Pokelet from its menu.
3. Move Pokelet from Applications to the Bin.
4. Remove any optional permissions for Pokelet under **System Settings → Privacy & Security** if you granted them.

See the [privacy policy](https://github.com/smcnab1/pokelet/blob/main/PRIVACY.md) for local data handling.
