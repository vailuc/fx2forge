# fx2forge

**User-level firmware personality manager for Cypress FX2 instruments.**

Cypress FX2-based instruments — the Hantek 6022BL/BE, Saleae Logic clones,
CWAV and SainSmart analyzers, and their many cousins — carry **no firmware of
their own**. The host computer uploads it on every attach, and the instrument
*becomes whatever it is fed*. The drivers look the firmware up by a canonical
filename — so the personality of the hardware on your bench is decided by
which blob answers to that name.

fx2forge manages that binding entirely in user space:

- a **library** of firmware blobs (`~/.local/share/fx2forge/library/`)
- **symlink personalities** in the driver search path
  (`~/.local/share/sigrok-firmware/`, which libsigrok searches before the
  system directories)
- **your own exotic firmware** as first-class citizens — import any `.fw`
  blob and bind it to any slot

No root. No `/usr/share` edits. No distro package surgery. Unplug, replug —
firmware loads fresh on every attach.

[![The sky above the bench — tide, grove, and meteor weather, live](https://raw.githubusercontent.com/vailuc/ForgeOpenBench/main/docs/images/FOB-observatory-sky.png)](https://vailuc.github.io/ForgeOpenBench/)
*[the observatory](https://vailuc.github.io/ForgeOpenBench/) — the sky above the bench: the tide, the grove, and the weather of attention, replayable since September*

## Why this exists

The Hantek 6022BL is a logic analyzer that enumerates as a Saleae clone
(`0925:3881`). sigrok's fx2lafw driver sees it and uploads whatever file
answers to `fx2lafw-saleae-logic.fw`. That file is normally the stock
8-channel firmware — but the same hardware happily runs the 16-channel
fx2lafw build instead, at half the sample rate. Which instrument do you own?
**Whichever you choose.** One command switches it; one more switches it back.

```
fx2forge use 16ch          # the $60 box is now a 16-channel analyzer
fx2forge use hantek-8ch    # and now it is the stock 8ch again
fx2forge reset             # and now it is whatever your distro shipped
```

## No firmware ships in this repo — by design

fx2forge arranges firmware; it does not duplicate it. The blobs are already
out there, canonically published by their own projects:

- **Already on your system?** Anyone with the `sigrok-firmware-fx2lafw`
  distro package has the full fx2lafw set in `/usr/share/sigrok-firmware/`.
  fx2forge seeds its library from there automatically — offline, no download.
- **Missing pieces?** `fx2forge fetch` downloads them from canonical
  upstreams: the official sigrok.org fx2lafw binary bundle, and the open
  reverse-engineered Hantek scope personalities from Ho-Ro's Hantek6022API
  (GPL-3.0). Every download is **sha256-verified against pinned hashes** —
  the tool refuses bits that aren't what it expects.

```
fx2forge fetch           # seed + download + verify, reports what it did
fx2forge fetch --check   # catalog coverage only, no network use
```

## Install

```
git clone https://github.com/vailuc/fx2forge
cd fx2forge
./fx2forge doctor      # verifies the environment, reports catalog coverage
./fx2forge fetch       # fills the library (mostly offline, from your system)
```

Python 3.8+, zero dependencies. The script runs in place; symlink it into
`~/.local/bin` if you want it on your PATH.

## Commands

| command | what it does |
|---|---|
| `fx2forge scan` | attached FX2 devices and their current personality state |
| `fx2forge status` | every canonical slot, what it resolves to, library inventory |
| `fx2forge use <variant>` | assign a personality (`16ch`, `hantek-8ch`, `saleae-stock`, or any library blob) |
| `fx2forge use <blob> --for <slot>` | bind any blob to any canonical slot — full control |
| `fx2forge add <file.fw>` | import your own exotic firmware into the library |
| `fx2forge fetch` | seed library from system dirs, download missing blobs from canonical upstreams (hash-verified) |
| `fx2forge reset` | remove managed links — back to distro behavior |
| `fx2forge doctor` | verify the environment end-to-end |

## Exotic firmware as user settings

The binding table is data, not code. `fx2forge add` imports any `.fw` blob —
the format doesn't matter (fx2lafw blobs are raw binary; the Hantek scope
personalities are Intel hex; the FX2 doesn't care what you feed it as long as
the host tool knows how to upload it). `--for` binds the blob to any canonical
filename; bindings persist in `~/.config/fx2forge/config.json`. If your device
family isn't in the built-in table, nothing is lost — the slot system doesn't
care what hardware is behind a filename. Measure first, generalize later: if
you bind something exotic and it works, that's a fact worth an issue or a PR.

## The honest caveats

- **Replug after switching.** FX2 devices load firmware at attach time;
  nothing changes for a device that stays plugged in.
- After upload, devices re-enumerate as a *different* USB identity
  (that's the firmware deciding what to be — expect the vanish-and-return).
- 16 channels at 12 MHz is not a free lunch over 8 at 24 MHz — you are
  trading rate for width. Pick per job.
- The scope-mode personalities (`hantek-6022bl-scope.fw` and friends) are a
  different upload path than the sigrok symlink mechanism — host tools
  upload them directly. They're in the fetch catalog because they belong in
  the same library, not because the symlink system drives them.
- Don't be surprised if the distro fx2lafw blobs differ byte-for-byte from
  the sigrok.org bundle — both are genuine builds of the same source, brewed
  by different toolchains. Per blob, fx2forge never overwrites: whichever
  origin seeded it first is the one that stays.
- Everything fx2forge does is reversible. `fx2forge reset` is the worst-case
  undo, and deleting the symlinks by hand is exactly as good.

## License

AGPL-3.0. fx2forge contains no firmware — the blobs it arranges are the work
of their respective projects (sigrok-firmware-fx2lafw: GPL-2.0+/LGPL-2.1+;
Ho-Ro/Hantek6022API scope personalities: GPL-3.0) and are fetched from their
canonical homes under their own licenses.

## Lineage

Born in the [Forge Open Bench](https://github.com/vailuc/ForgeOpenBench)
project as the WaveForge firmware management system; extracted, generalized,
and hardened as a standalone tool. The instrument's identity lives in the
firmware, not the chassis.
