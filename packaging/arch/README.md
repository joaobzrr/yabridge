# Arch packaging — yabridge popup fix

This package builds the owner fork of
[yabridge](https://github.com/joaobzrr/yabridge) at the exact upstream base
used by production plus the two commits from
[PR #544](https://github.com/robbert-vdh/yabridge/pull/544).

| Item | Value |
|---|---|
| Upstream | `https://github.com/robbert-vdh/yabridge` |
| Upstream base | `7529c2d67330f7507649e903ce90782b58153a95` (master, 2026-11-08) |
| PR head | `4681bbd5dbfbc233608e83c6074c180fbb8be39e` |
| Downstream branch | `pr544-popup-menus` |
| Integration branch | `downstream` (fix + packaging) |
| Architecture | 64-bit only (`-Dbitbridge=false`) |
| Build | `meson setup build --cross-file cross-wine.conf --buildtype=release --unity=on -Dbitbridge=false`, then `ninja -C build` |

The patch is not merged upstream. It strips `WS_SYSMENU` from captionless,
non-resizable top-level popup windows that do not use `WS_EX_APPWINDOW`, while
an editor is open. Wine then maps them as override-redirect windows, so the
window manager no longer dismisses JUCE menus.

The production environment currently loads the same build from
`~/.local/bin`, which precedes `/usr/bin` on `$PATH`. The package is an
alternative reproducible installation path; it is not required for the current
production layout.
