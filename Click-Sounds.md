# Click sounds

Pokelet offers optional sounds when you click. Sounds are off by default.

## Choose a sound

1. Open **Pokelet Studio → Sounds**.
2. Select a built-in sound or import a short audio clip.
3. Use the preview control to hear it.
4. Adjust playback mode, volume and mute settings.

Imported audio is kept locally; see the [privacy policy](https://github.com/smcnab1/pokelet/blob/main/PRIVACY.md).

## Playback modes

| Mode | What happens |
| --- | --- |
| **Every click** | Pokelet plays the selected sound for clicks while the pointer is on. |
| **Interactive clicks only** | Pokelet tries to identify interactive elements, such as buttons, links and text fields, using macOS Accessibility information. Clicks that cannot be identified are silent. |

**Interactive clicks only** requires Accessibility access that is already available to the app. If access is absent or revoked, that mode may be silent. To get audible feedback without it, choose **Every click**.

Pokelet does not read the text or contents of clicked controls for this feature. Results of the interaction checks are discarded after the click.

## No sound?

Check that sound is enabled, Pokelet is not muted, your Mac output device and volume are correct, and the selected playback mode fits your needs. Use **Preview sound** to separate audio-output issues from click-detection behaviour.
