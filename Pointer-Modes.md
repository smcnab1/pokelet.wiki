# Pointer modes

Pokelet offers several ways to show its characters. Choose and preview them in **Pokelet Studio**.

| Mode | Behaviour | Useful for |
| --- | --- | --- |
| **Companion** | Character follows beside your native cursor, with click reactions. | Everyday use. |
| **Click-only** | Character appears briefly at the click position. | Less visual activity between clicks. |
| **Replace in Studio** | Hides the native pointer only in eligible active Studio areas, replacing it with the character there. | Trying the replacement appearance inside Studio. |

## Companion

The regular macOS pointer remains available, so you can still see the exact native cursor position. This is the simplest place to start.

## Click-only

Enable **Click-only** in the Studio controls. Move your pointer normally; the animated character responds at click time instead of continuously following the cursor.

## Replace in Studio

This mode is **limited to eligible regions of the Studio window**. Outside those regions, the native macOS pointer reappears. It is not a system-wide cursor replacement feature.

## What about Presentation Mode?

Experimental Presentation Mode click suppression is **not available in public Release builds**. It is tested only in controlled Debug acceptance sessions. Do not confuse it with [Presenter Arm](https://github.com/smcnab1/pokelet/wiki/Presenter-Arm), which is a visible pointer effect.

## Troubleshooting

If the character does not appear as expected, check whether the pointer is enabled, whether Click-only is active and whether macOS Reduce Motion is affecting animation. See [Troubleshooting](https://github.com/smcnab1/pokelet/wiki/Troubleshooting).
