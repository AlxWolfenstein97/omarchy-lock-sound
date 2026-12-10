# Lock Sound

**Omarchy's own lock screen, plus one thing: a wrong password plays your
theme's "denied" sound. With the [HEV Suit](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme)
theme, that's the suit announcing "biohazard detected".**

![Lock Sound: a wrong password plays the theme's sounds/denied.ogg](preview.png)

## Install

Lock Sound plays the sound through the small `omarchy-sound` player that
[HEV Suit sound hooks](https://github.com/AlxWolfenstein97/omarchy-hev-suit-sound-hooks)
installs, so set that up first (it also explains how to get the HEV Suit
theme).

Then add Lock Sound. It's on the [Omarchy plugin marketplace](https://plugins.omarchy.org/plugin.html?id=io.github.alxwolfenstein97.lock-sound).
Paste this into a terminal:

```bash
omarchy plugin add https://github.com/AlxWolfenstein97/omarchy-lock-sound.git --enable
omarchy-restart-shell
```

It takes the stock lock screen's place. If you made your own copy of the
lock screen with `omarchy plugin clone`, remove that copy first: only one
lock screen can be active.

## Use it

Lock your screen and type a wrong password. With HEV Suit as your theme, you
hear the warning. With a theme that has no `sounds/denied.ogg`, nothing plays
and it's just the normal lock screen.

Any theme can use it: a theme only needs a `sounds/denied.ogg` file.

## Remove it

```bash
omarchy plugin remove io.github.alxwolfenstein97.lock-sound --yes
omarchy-restart-shell
```

The stock lock screen comes back.

## Why it's a plugin

Omarchy's lock screen has no hook for a failed password. The only way to
change it is `omarchy plugin clone omarchy.lock`, which leaves a private copy
on one machine. Lock Sound is that copy, published, so anyone with a
sound-carrying theme can hear it.

## Similar plugins

- [HEV Suit sound hooks](https://github.com/AlxWolfenstein97/omarchy-hev-suit-sound-hooks):
  the login, battery and update sounds.
- The Oma plugins, like [OmaHud](https://github.com/AlxWolfenstein97/omahud)
  and [OmaOBS](https://github.com/AlxWolfenstein97/omaobs), carry your theme's
  colors into other apps. [Chroma](https://github.com/AlxWolfenstein97/chroma)'s
  README lists them all.

<details>
<summary><strong>How it works</strong> (for marketplace review and the curious)</summary>

A copy of Omarchy 4.6.1's `omarchy.lock` with `"clonedFrom": "omarchy.lock"`
in its manifest, so Omarchy turns the stock lock off while this one is
enabled. Compared with stock, it adds two things:

- in `Service.qml`, `handlePasswordFailure()` also runs
  `Quickshell.execDetached(["omarchy-sound", "denied"])`. `omarchy-sound`
  plays `~/.local/state/omarchy/current/theme/sounds/denied.ogg` if it
  exists, and does nothing otherwise;
- in `LockView.qml`, the password field is also read-only while input is
  disabled (the lock preview), because Qt 6.12 can still paste the clipboard
  into a disabled field that isn't read-only.

`FingerprintModel.js` is unchanged, and the stock `poster.sh` (the still
frame for video wallpapers) is used from Omarchy's own folder. When Omarchy's
lock changes, this repo catches up, and `omarchy plugin update` brings it to
you. Lock Sound writes no files and ships no audio.

### Credits

- [Omarchy](https://omarchy.org/): the lock screen this copies.
- The HEV voice is credited on the
  [HEV Suit theme](https://github.com/AlxWolfenstein97/omarchy-hev-suit-theme).

</details>

## License

MIT for this packaging. Omarchy itself remains under its own terms.
