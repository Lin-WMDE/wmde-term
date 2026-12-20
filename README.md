# WMDE Terminal

Terminal emulator for the WMDE desktop (COSMIC-based).

WMDE Terminal is part of the [WMDE desktop](https://wmde.fun) and is a fork of
[pop-os/cosmic-term](https://github.com/pop-os/cosmic-term) by System76, rebranded for WMDE.
Original authorship and copyright are retained.

It is built on [alacritty\_terminal](https://docs.rs/alacritty_terminal) from the
[alacritty](https://github.com/alacritty/alacritty) project, and provides bidirectional
rendering and ligatures through a custom renderer based on
[cosmic-text](https://github.com/pop-os/cosmic-text).

The `wgpu` feature, enabled by default, supports GPU rendering using `glyphon`
and `wgpu`. If `wgpu` is not enabled or fails to initialize, then rendering falls
back to using `softbuffer` and `tiny-skia`.

## Color Schemes

The built-in schemes are `WMDE Dark` and `WMDE Light`, compiled in, plus every scheme in
the [color-schemes](color-schemes) folder, which the package installs to
`/usr/share/wmde-term/color-schemes` and the terminal reads from there at startup. Those
files do not say whether a scheme is dark or light: a dark background (or, without one, a
light foreground) puts it among the dark ones. A config that still names the pre-rebrand
`COSMIC Dark`/`COSMIC Light` is migrated to `WMDE Dark`/`WMDE Light` on startup.

Custom color schemes can be imported from the `View -> Color schemes...` menu item; an
imported scheme with the name of a built-in one replaces it.

## Build (Arch Linux)

A `PKGBUILD` is provided:

```sh
makepkg -si
```
