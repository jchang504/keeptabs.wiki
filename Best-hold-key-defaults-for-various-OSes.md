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
| 2 | Alt+tab app switching leads to hold key stuck | Release hold key on window change; for Windows, this at least prevents getting stuck when switching to another Chrome window; TODO: unfortunately, it doesn't work when switching to other apps |
| 2 | Alt+space opens the window menu, causes hold key to get stuck | Cleared by tapping alt again; or can be disabled with [AutoHotkey](https://autohotkey.com/) |
| 1 | Alt+left shortcut for "back" is blocked | Don't block keydown events for non-alphabetic, non-built-in keys |
| 1 | Alt+up/down shortcut for switching conversations on messenger.com is blocked | Don't block keydown events for non-alphabetic, non-built-in keys |

## Meta (Windows key)

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | OS shortcut for "view desktop" (Windows+space) blocks built-in previous tab hotkey | Can be disabled with [AutoHotkey](https://autohotkey.com/) |

# Mac

## Control

All Control shortcuts on Mac OS Sierra get properly blocked by our extension. Any shortcuts that involve more than just the Control modifier key execute properly.

**NOTE:** All of these listed Control hotkeys are properly blocked by our extension!

| Hotkey | Function |
| --- | --- |
| Control-H | Delete the character to the left of the insertion point. Or use Delete. |
| Control-D | Delete the character to the right of the insertion point. Or use Fn-Delete. |
| Control-K | Delete the text between the insertion point and the end of the line or paragraph. |
| Control-A | Move to the beginning of the line or paragraph. |
| Control-E | Move to the end of a line or paragraph. |
| Control-F | Move one character forward. |
| Control-B | Move one character backward. |
| Control-L | Center the cursor or selection in the visible area. |
| Control-P | Move up one line. |
| Control-N | Move down one line. |
| Control-O | Insert a new line after the insertion point. |
| Control-T | Swap the character behind the insertion point with the character in front of the insertion point. |

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 1 | Control+arrow desktop switching leads to hold key stuck | Release hold key on window change (including switch to `WINDOW_ID_NONE`, i.e. not focused on a Chrome window); this matches the behavior of using a built-in hotkey. For left and right it works perfectly; TODO: up and down still get stuck |

## Option

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 2 | Some letters (e, i, o) with option still cause text entry because of weird special characters stuff | Probably unfixable; user would just have to avoid using those as hotkeys (or we block them in options) |

## Meta (Cmd)

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Browser shortcuts are either overridden or have to be avoided as hotkeys (there's a lot: a, c, d, e, f, g, h, ... basically all the letters) | Unfixable |

# Ubuntu

## Control

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Browser shortcuts are either overridden or have to be avoided as hotkeys (there's a lot: a, c, d, e, f, g, h, ... basically all the letters) | Unfixable |

## Alt

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 2 | Alt+tab app switching, Ctrl+Alt+direction workspace switching, and Ctrl+Alt+L (lock screen) leads to hold key stuck | Release hold key on window change (including switch to `WINDOW_ID_NONE`, i.e. not focused on a Chrome window); this matches the behavior of using a built-in hotkey; TODO: for workspace switching, it only seems to work when switching to another workspace with a Chrome window focused |
| 1 | Alt+left shortcut for "back" is blocked | Don't block keydown events for non-alphabetic, non-built-in keys |
| 1 | Alt+up/down shortcut for switching conversations on messenger.com is blocked | Don't block keydown events for non-alphabetic, non-built-in keys |
| 1 | Alt+space opens the window menu | Can disable in System Settings > Keyboard > Shortcuts > Windows: Disable the "Activate the window menu" shortcut by clicking the shortcut and hitting backspace |
| 1 | Alt (tap) opens command launcher | Can disable in System Settings > Keyboard > Shortcuts > Launchers: Disable the "Key to show the HUD" shortcut by clicking the shortcut and hitting backspace |

## Meta (Windows key)

| Badness (1-3) | Problem | Solution |
| --- | --- | --- |
| 3 | Some custom hotkeys trigger search (e.g. f, c -- seems related to certain file types e.g. files and folders, photos) | Probably unfixable |
| 2 | Holding key causes shortcut reference to come up | Can disable with Unity Tweak Tool > Unity > Additional: Uncheck "Hold Super for keyboard shortcuts" |