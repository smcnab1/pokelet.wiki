# Troubleshooting

## Nothing appears when I move the pointer

- Confirm Pokelet is running and choose **Enable Pointer** from the hand icon in the menu bar.
- Check **Click-only**. In that mode the character appears at click time, not continuously.
- Open Studio and test the character in the preview.
- If a menu bar manager hides the icon, reopen Pokelet from Applications or the Dock where visible.

## The shortcut conflicts with another app

The default **Option–Command–P** also has a Finder function. Choose another shortcut under **Studio → General**. Your saved shortcut persists across upgrades.

## I cannot see the overlay in a recording

Capture the full display, check the recorder's preview and make a short test. See [Recording & sharing](https://github.com/smcnab1/pokelet/wiki/Recording-and-Screen-Sharing).

## Click sounds are silent

- Check the sound is enabled and not muted.
- Try **Preview sound** to check the audio device.
- If using **Interactive clicks only**, try **Every click**. Interactive mode depends on available Accessibility information.

See [Click sounds](https://github.com/smcnab1/pokelet/wiki/Click-Sounds).

## Studio is closed but Pokelet is still running

This is normal. Closing the window does not quit the menu bar app. Choose **Quit Pokelet** from the Pokelet menu or use **Command–Q** when it is active.

## macOS blocks the app at first launch

Check the release notes and installer verification before deciding whether to use Apple's per-app **Open Anyway** option. Do not globally disable Gatekeeper or bypass malware warnings. See [Installation](https://github.com/smcnab1/pokelet/wiki/Installation).

## The normal macOS cursor does not return

Try disabling the pointer from the Pokelet menu, then quitting the app. The normal pointer should return when Pokelet quits. If it does not, report a bug with your macOS version and the steps leading to the issue. Do not use experimental input-suppression testing on your daily setup.

## Still stuck?

Visit [Help & feedback](https://github.com/smcnab1/pokelet/wiki/Help-and-Feedback). For suspected vulnerabilities, use the [private security reporting route](https://github.com/smcnab1/pokelet/security/policy), not a public issue.
