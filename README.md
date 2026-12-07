# Affinity on Linux Wine Builder

Wine with the Affinity patch set, built and released for the
[Affinity on Linux Manager](https://github.com/jfacemyer/Affinity-on-Linux-Manager).

Affinity by Canva runs on Linux under Wine, but stock Wine leaves it slow, with
broken windows and dialogs, and missing pieces it needs. This repository carries
a set of Wine patches that fix those problems, the scripts that build Wine with
them, and the finished builds as GitHub Releases. The Manager downloads a build
from here, checks it against its catalog, and installs it into the prefix
Affinity runs in, so most people never build anything themselves.

## Releases

Each release is one Wine version with the patch set applied, named after the
Wine version and a revision:

- **11.22-r4**: Wine 11.22, fourth revision of the patch set.
- **12.0-rc1-r3**: Wine 12.0-rc1, third revision.

A new revision means the patches changed on the same Wine version: a fix added,
one replaced, or one dropped because Wine now does the same itself. Every
release's notes say what changed from the one before and how it was tested.

Builds are on the [Releases](https://github.com/jfacemyer/Affinity-on-Linux-Wine-Builder/releases)
page as `.tar.xz` archives, with their SHA-256 in the notes.

### How the Manager uses them

The Manager keeps a catalog of these builds, with each archive's checksum and a
fingerprint of its key libraries, so it can tell which build a prefix is
running. One build is marked **recommended**: that is the one a new install
gets and the one Update offers. The others can still be chosen, for instance to
try a release candidate of the next Wine early, or to go back to an earlier
build. A prefix can be switched between builds at any time; Wine is the only
thing that changes.

## What the patches fix

The set is well over a hundred patches. Most are small and each fixes one thing;
grouped by what you notice:

**Drawing speed (Direct2D).** Affinity draws its interface and much of the
canvas through Direct2D, and Wine's Direct2D was the main source of lag: the
rulers alone rebuilt about a thousand small paths on every redraw. The patches
cache finished path geometry, cut quadratic work out of closing a path, build
outlines and fills only when first needed, batch consecutive draws that share
state, and reuse GPU buffers instead of making new ones. Large paths (a big SVG
or PDF import) are triangulated in parallel. Several correctness fixes come
with them: miter limits, arcs in transformed paths, bitmap brushes, hairline
strokes.

**A hardware-drawn interface.** Affinity's panels and dialogs are WPF, which
fell back to software drawing under Wine. The patches restore the Vulkan
capabilities WPF checks for, then fix what hardware drawing exposed: black
popups, every window one frame behind under Xwayland, lost swapchains, and a
crash on a stale handle. Brush and canvas response improve with them (buffers in
mappable memory, mailbox presentation).

**Windows, focus and maximize.** Owned tool windows and panels move and stack
correctly, modal dialogs stay above their owner and get the focus, popups no
longer close by themselves, and a window the desktop shows again after sleep or
a blanked screen is restored without stealing focus. Maximized windows fill the
screen without spilling onto the next monitor.

**File dialogs.** Open and Save use the desktop's own file chooser through the
XDG Desktop Portal, open in the document's folder, name Affinity in their
title, record chosen files in the recent lists, and give the focus back
afterwards. Show in Explorer opens the desktop's file manager with the file
selected.

**Pen tablets.** WinTab pressure works in Affinity: tablet events are filtered as
pointer input, each axis is kept until an event carries it, buttons are numbered
the way Windows numbers them, and a full packet queue drops the oldest packet,
not the newest.

**Clipboard and drag and drop.** Dragging files in from the desktop and
between windows keeps its position and modifier keys, and a drop target's
effects are reported correctly.

**Fonts and text (DirectWrite).** Cached glyphs are keyed by rendering mode, the
last-resort font falls back to the system collection, and the shared font
collections are locked, which fixed crashes when several threads used them.

**OpenCL.** Affinity's GPU acceleration runs through Wine's OpenCL bridge,
patched to fire callbacks from a dispatcher thread, cache what does not change,
and bridge the OpenCL 2.x functions Affinity calls.

**Startup, exit and sign-in.** Affinity no longer hangs on exit waiting for a
lock an exited thread held, the Canva sign-in link reaches the running Affinity,
and the WinRT pieces Affinity needs are present. Printers appear even in a
prefix made by another user, such as one an AppImage ships.

Each patch's own header says what it fixes and why. The patches for a Wine
version are in `patches/wine-<version>/` on that version's branch.

## Branches

| Branch | Contents |
|---|---|
| `wine-11.22-patches` | The patch set and build script for Wine 11.22 |
| `wine-12.0-rc1-patches` | The same set ported to Wine 12.0-rc1 |
| `main` | The original builder and older patch sets (up to Wine 11.20) |

Releases are built from the version branches, and their tags (`11.22-r4`,
`12.0-rc1-r3`) point at the exact commit each was built from.

## Reporting a problem

In the Manager, **Report a problem** in the top bar opens an issue in the right
project with your Manager, Affinity and Wine versions filled in. Or open one
directly in this repository's
[issues](https://github.com/jfacemyer/Affinity-on-Linux-Wine-Builder/issues).
Please say which build you are on (for example `11.22-r4`), what you did, and
what happened, and whether the same happens on the previous revision.

## Building

You only need this to build Wine yourself; the Manager installs the released
builds.

### With the version script

Each version branch has a script for its Wine version, the one its releases are
built with:

```sh
git clone -b wine-11.22-patches https://github.com/jfacemyer/Affinity-on-Linux-Wine-Builder.git
cd Affinity-on-Linux-Wine-Builder
./Build-Wine-11.22.sh
```

It downloads the Wine source if it is not there, applies
`patches/wine-11.22/`, builds 32-bit and 64-bit Wine, and installs it to
`wine-install/`. It assumes the build dependencies are installed.

Environment variables:

- `BUILD_THREADS`: number of build threads (default: all cores)
- `INSTALL_PREFIX`: where to install (default: `./wine-install`)
- `CFLAGS`, `CROSSCFLAGS`, `CROSSCXXFLAGS`, `CROSSLDFLAGS`: compiler flags

### With the general script

`build-wine.sh` runs directly on Arch, Fedora, or Debian and Ubuntu, and
installs the build dependencies itself. Run it from the Wine source directory,
from its parent (source in `./wine-src/`), or from this repository (source in
`../wine-src/`):

```sh
cd /path/to/wine-source
/path/to/Affinity-on-Linux-Wine-Builder/build-wine.sh
```

It detects your CPU threads and package manager, applies the matching patches
from `patches/`, builds 32-bit and 64-bit Wine, and installs to `wine-install/`.

```sh
BUILD_THREADS=8 ./build-wine.sh       # 8 threads (default: all cores)
BUILD_DEBUG=1 ./build-wine.sh         # with debug symbols
BUILD_WAYLAND=0 ./build-wine.sh       # without Wayland support
```

### In a container

```sh
podman build -t affinity-wine-builder -f Containerfile

cd /path/to/wine-source
podman run --rm --init -it -v ./:/wine-builder/wine-src affinity-wine-builder

# with options
podman run --rm --init -it -e BUILD_THREADS=8 -e BUILD_DEBUG=1 \
  -v ./:/wine-builder/wine-src affinity-wine-builder
```

`docker` works in place of `podman`. On Fedora, or any distribution using
SELinux, add `:Z` to the bind mount (`-v ./:/wine-builder/wine-src:Z`).

## Credits

This project began as a fork of Mattscreative's Affinity Wine builder, itself
built on daegalus's wine-builder, with Mario Roy's patches for Wine 9.14 to
10.11. The patch set grew from
[ElementalWarrior's Wine branch](https://gitlab.winehq.org/ElementalWarrior/wine/-/commits/affinity-photo3-wine9.13-part3)
for Affinity. Thanks to all of them, and to the Wine project. See
[Credits.md](Credits.md) and the [FAQ](FAQ.md).

## License

Wine and the patches to it are under the LGPL 2.1 or later, as Wine is. The
build scripts are under the GNU GPL version 2 ([LICENSE](LICENSE)).
