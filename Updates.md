# Update Pokelet

Public releases, including **Pokelet 1.3.0 Beta 3**, use manual updates. Open **Pokelet Studio → Updates** to see your installed version and build. You can also choose **Updates…** from the Pokelet menu.

## Check for and install an update

1. Select **Download from GitHub Releases** in Updates, or open [GitHub Releases](https://github.com/smcnab1/pokelet/releases) directly. Compare the installed version and build with the release notes and choose the latest suitable release. Betas are marked **Pre-release**.
2. Download the `.dmg` and its matching verification files from that release. Follow [Verify a download](https://github.com/smcnab1/pokelet/wiki/Verifying-Downloads) before opening the installer.
3. Quit Pokelet, then follow [Installation](https://github.com/smcnab1/pokelet/wiki/Installation) to replace the copy in Applications and reopen it. Your saved settings and shortcut carry over.

## Automatic checks in signed builds

Sparkle update checks and in-app installation are implemented for builds configured for a signed stable update feed. These features are currently disabled in public releases.

In a supported signed build, choose **Check for Updates…** in Studio or the Pokelet menu to check for a compatible stable release. Turn on **Automatically check for updates** in **Pokelet Studio → Updates** to let Pokelet check in the background. When an update appears, choose **View Update…** in Studio or **Update Available…** in the Pokelet menu. Read the release notes and choose **Install Update** when you’re ready, then follow the prompts to relaunch.

## What’s New

Select **What’s New & Version History…** in Updates to read the bundled notes for your version and earlier releases, even when you’re offline. After an upgrade, Studio offers to show What’s New for the new build until you’ve viewed it. You can reopen it any time.

## If an update fails

- **A check or download fails:** Check your connection and try again. If a signed build still can’t check for updates, use the manual steps above.
- **Verification fails:** Stop and download a fresh installer and matching verification files from [GitHub Releases](https://github.com/smcnab1/pokelet/releases). Continue only after verification succeeds.
- **Pokelet still shows the old version:** Quit Pokelet, make sure you replaced the copy in Applications, then reopen it from Applications. If macOS blocks the new copy, follow the first-launch guidance in [Installation](https://github.com/smcnab1/pokelet/wiki/Installation).
