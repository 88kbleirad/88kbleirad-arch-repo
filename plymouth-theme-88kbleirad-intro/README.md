# plymouth-theme-88kbleirad-intro

Plymouth boot theme: the 88KBLEIRAD intro animation, 471 frames at
1920x1080 @ 60 fps, stored as 24-bit uncompressed BMP (plymouth's opaque
fast-blit path, ~5-8 ms/frame on host CPU; PNG full-HD is ~21 ms/frame and
falls well short of 60 fps).

## Contents

- `/usr/share/plymouth/themes/88kbleirad-intro/88kbleirad-intro.plymouth`
- `/usr/share/plymouth/themes/88kbleirad-intro/88kbleirad-intro.script`
- `/usr/share/plymouth/themes/88kbleirad-intro/frame-0.bmp` ... `frame-470.bmp`

Plays once in real time (~7.85 s), then holds the final frame (no loop).
The script guards the first refresh callback so frame 0 is not skipped.

## Install / activate

The `.install` scriptlet runs `plymouth-set-default-theme -R 88kbleirad-intro`,
which sets `Theme=88kbleirad-intro` in `/etc/plymouth/plymouthd.conf` and
rebuilds the initramfs (`mkinitcpio --allpresets`), because the plymouth
initcpio hook embeds the theme directory. No extra manual step is needed.

## Source payload

The source tarball is the prebuilt frame set (exact bytes of the known-good
theme), hosted on the `sources` release tag of this repository:

    https://github.com/88kbleirad/88kbleirad-arch-repo/releases/download/sources/plymouth-theme-88kbleirad-intro-1.0-frames.tar.zst

It is 2.8 GB logical (471 x 6.2 MB BMP) and ~95 MB as zstd -19 (the git
repository cannot hold it; GitHub rejects files >100 MB). The original
source video is `88KBLEIRAD-Intro-V6.mp4`: frames were produced with
`ffmpeg -vf "fps=60,palettegen=stats_mode=full:reserve_transparent=0"` +
`paletteuse=dither=floyd_steinberg` (471 frames) and converted to 24-bit BMP;
that ffmpeg pipeline was deliberately NOT used at package-build time because
palette output is ffmpeg-version dependent and would not be byte-identical
to the verified theme.

## Update flow

Change the theme -> bump `pkgrel` (or `pkgver`) -> re-upload the payload to
the `sources` release (new filename) -> update `source`/`sha256sums` ->
commit/merge -> dispatch the signed production workflow -> clients get it
with `pacman -Syu`.

## Rollback / uninstall notes

- Other theme: `sudo plymouth-set-default-theme -R cachyos-bootanimation`
  then rebuild the initramfs.
- `pacman -R plymouth-theme-88kbleirad-intro` leaves `Theme=` untouched; set
  another theme first.
