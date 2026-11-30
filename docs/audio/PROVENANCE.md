# Audio stem provenance

Rendered offline with [Lumina SFX](https://github.com/LuminaBench/lumina-sfx)
v1.5.0 on 2026-11-30. Every file is a game-owned snapshot: the remix QA passed
(`pass: true`) and the exported checksum was recorded by the tool. AAC/m4a
alternates were encoded from the Opus delivery with FFmpeg (`-c:a aac -b:a 64k`).
Lumina's licence permits rendering, modifying and shipping these sounds in
commercial games without audio attribution, and forbids redistributing the
collection as a competing sound library. Source recordings are CC0-1.0 where
credited.

| Stem id | Lumina source id | Recording credit | Opus file | AAC alternate |
|---|---|---|---|---|
| `thud` | `rock-pile-impact` | Foley_Rocks_Stones_Impacts_Mono.wav — Nox_Sound (CC0-1.0) | `thud.opus` | `thud.m4a` |
| `crack` | `armor-break-dry-crack-and-scrape` | Light Switch ON / OFF — FillSoko (CC0-1.0) | `crack.opus` | `crack.m4a` |
| `debris` | `stone-cairn-fragments-land-below` | Concrete Breaks Several Denoised — loganzsound (CC0-1.0) | `debris.opus` | `debris.m4a` |
| `ring` | `metal-ricochet` | Studio original (no recording credit) | `ring.opus` | `ring.m4a` |
| `shimmer` | `window-glass-shatter` | Glass Break — unfa (CC0-1.0) | `shimmer.opus` | `shimmer.m4a` |
| `hiss` | `truck-air-brake-release` | air_brakes_loud_fade_out.wav — rabbydaw (CC0-1.0) | `hiss.opus` | `hiss.m4a` |
| `fizz` | `diesel-truck-shift-and-air-release` | Truck Revving Idling Engine Sound — wesleywestmusic; air_brakes_loud_fade_out.wav — rabbydaw (CC0-1.0) | `fizz.opus` | `fizz.m4a` |
| `click` | `camera-shutter-button-press` | Normal click — Breviceps (CC0-1.0) | `click.opus` | `click.m4a` |
| `engine` | `displacement-cargo-vessel-enclosed-wheelhouse-vibration-loop` | Boat engine.wav — XiiiSamples; Diesel engine idle and gas — Iridiuss (CC0-1.0) | `engine.opus` | `engine.m4a` |
| `creak` | `icy-crust-footstep` | Footsteps in icy snow — AugustSandberg (CC0-1.0) | `creak.opus` | `creak.m4a` |
| `tap` | `mechanical-ui-click` | Light Switch ON / OFF — FillSoko (CC0-1.0) | `tap.opus` | `tap.m4a` |
| `toggle` | `camera-shutter-button-double-click` | Normal click — Breviceps (CC0-1.0) | `toggle.opus` | `toggle.m4a` |
| `confirm` | `soft-touch-acknowledgement` | Studio original (no recording credit) | `confirm.opus` | `confirm.m4a` |
| `danger` | `radio-alert-acknowledged-by-hand` | microwave beep.wav — photogtony; SWITCH BUTTON PRESSING.wav — EricsSoundschmiede (both CC0-1.0) | `danger.opus` | `danger.m4a` |
| `ambience` | `freefall-wind-close-loop` | flag.wav — GeorgeHopkins; Fabric Flapping — IENBA (both CC0-1.0) | `ambience.opus` | `ambience.m4a` |

## QA and checksums (new stems)

Each remix printed `pass: true` with no errors. The exported-file SHA-256 from
that JSON stdout is recorded below (master SHA-256 in parentheses where useful).

| Stem | QA | Exported SHA-256 | Master SHA-256 |
|---|---|---|---|
| `tap` | pass | `b52fb1bc91dbcaa1b4fbe1c6f0841d2b0154389642d43480991ea4fd401fe127` | `fcc8dc78ebe098ce60f6e5da0c78b63e0d8009dbd3ba9369a26af1cf1da5e6c0` |
| `toggle` | pass | `27d1a2433b54a90ef02ada7cd8d652464f5103e2e2467ab8ceee741c1938151f` | `9514ee3ceaacf851887a267a71767c0884214a94d3ab2c53c1ee6548895cbfe1` |
| `confirm` | pass | `56c9d09b5cc9e885167713555902399087a0e815139675ff2dd9a4f3b01fbd4c` | `35209d0dd65c052914ccae079d70bca9090ca7c1717be75a2b889f4b1cb0eff4` |
| `danger` | pass | `98f72458d876482e9278ae7c1125b0eaa45e8bbdaba080d09f53d1c409d65f4b` | `88d97bfc4f83791e6da212b6ac8cd0a30b85514553e9b1bd23f532c0c4f4aaa2` |
| `ambience` | pass | `1bdb3c871ac8f10bb0f26306471314d56ef5af8b4f5a63ed75d46d909ad67e45` | `56c5ea66408798042f56d1a207745300957bad60fc78d358cb0c59dd09de18f1` |

`ambience.opus` was re-encoded from the QA-verified Opus master at 48 kbps
(mono) with FFmpeg to meet the <60 KB aim: 80,785 → 50,090 bytes, duration
unchanged at 9.006 s. Delivered-file SHA-256:
`96b3c009d22331d63bf935f986559f8d87924ba2039e94d3d099d6c14941c3ad`.
`ambience.m4a` is encoded from that delivered Opus.

`npm run --silent levels:audit` on the five source recipes reported
`sounds: 5, failed: 0`, with a balanced level error of 0 dB. An attempt to use
`remix --report` on a single source id was rejected (`--report and --stems
require a version 2 scene`); it did not affect the delivered assets.

## Payload

15 Opus stems (181,852 bytes) + 15 AAC/m4a alternates (186,785 bytes) =
**368,637 bytes (~360 KiB) total**. All 30 files were checked with FFprobe:
Opus and AAC codecs respectively, durations 0.29–9.01 s as listed above.

To regenerate, see `docs/sound.md` → Offline authoring with Lumina SFX.
