# Introduction

If we want to use Roger's proposed [solution](https://github.com/jchang504/keeptabs/issues/15#issuecomment-315638595) to #15, we need to find good default hold key choices for at least the 3 major OSes (Windows, Mac, Ubuntu). Note that we are limited to the actual modifier keys (control, alt/option, Windows key/Cmd) when using this method. The two factors we're optimizing for are:

1) Convenient location (or easy method for remapping to convenient location)
2) Lack of interference with browser and OS shortcuts (and/or ways to remap them to remove interference)

This page will be the central place for recording notes and problems with each of the possible hold key choices for each OS, so we can determine what the best default choices for each OS are according to the above criteria.

# Windows

## Control

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Browser shortcuts are either overridden or have to be avoided as hotkeys (there's a lot: a, c, d, e, f, g, h, ... basically all the letters) | Unfixable |

## Alt

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Alt+left shortcut for "back" is blocked | TODO: Maybe don't block keydown events for non-alphabetic, non-built-in keys |
| 2 | Alt+tab app switching leads to hold key stuck | TODO: Maybe cancel hold key when an invalid (non-alphabetic, non-built-in) key is presssed |
| 2 | Alt+space opens the window menu, causes hold key to get stuck | Cleared by tapping alt again; or can be disabled with [AutoHotkey](https://autohotkey.com/) |
| 1 | Alt+up/down shortcut for switching conversations on messenger.com is blocked | TODO: Maybe don't block keydown events for non-alphabetic, non-built-in keys |

## Meta (Windows key)

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | OS shortcut for "view desktop" (Windows+space) blocks built-in previous tab hotkey | Can be disabled with [AutoHotkey](https://autohotkey.com/) |

# Mac

## Control

## Option

## Meta (Cmd)

# Ubuntu

## Control

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Browser shortcuts are either overridden or have to be avoided as hotkeys (there's a lot: a, c, d, e, f, g, h, ... basically all the letters) | Unfixable |

## Alt

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Alt+left shortcut for "back" is blocked | TODO: Maybe don't block keydown events for non-alphabetic, non-built-in keys |
| 2 | Alt+tab app switching and Ctrl+Alt+direction workspace switching leads to hold key stuck | TODO: Maybe cancel hold key when an invalid (non-alphabetic, non-built-in) key is presssed |
| 1 | Alt+up/down shortcut for switching conversations on messenger.com is blocked | TODO: Maybe don't block keydown events for non-alphabetic, non-built-in keys |
| 1 | Alt+space opens the window menu | Can disable in System Settings > Keyboard > Shortcuts > Windows: Disable the "Activate the window menu" shortcut by clicking the shortcut and hitting backspace |
| 1 | Alt (tap) opens command launcher | Can disable in System Settings > Keyboard > Shortcuts > Launchers: Disable the "Key to show the HUD" shortcut by clicking the shortcut and hitting backspace |

## Meta (Windows key)

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Some custom hotkeys trigger search (e.g. f, c -- seems related to certain file types e.g. files and folders, photos) | Probably unfixable |
| 2 | Holding key causes shortcut reference to come up | Can disable with Unity Tweak Tool > Unity > Additional: Uncheck "Hold Super for keyboard shortcuts" |