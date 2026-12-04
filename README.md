# Vix V4.29 Releases

Official binary feed for Vix V4 (`4.29.0.0`).

- **Version:** `V4.29` (`4.29.0.0`)
- **JAR (`Aurora-Ghost-Injector.jar`):** `version.txt` (`5b5d04f8306b122b1c9fd2533313aa6c5255a356122d127135bd16c0b2000e43`)
- **Launcher (`Vix.exe`):** `exe_version.txt` (`04ee06581aff87213bc4c9e25de6ff151e23dea73fdf842f6d65910f7c42997f`)

## Highlights (V4.29)
- **O(1) Registry & 1-Pass ESP/HUD:** Eliminated Stream/Optional allocations in `ModuleManager`/`Module` lookups, consolidated `ESP/Shaders/Chams` onto a reusable per-frame entity snapshot, and added automatic world-change cache resets.
- **Instant Lethal DoubleHand:** Zero-delay `PRIORITY_SURVIVAL` Tick-0 Totem swap under critical HP (`<= 7.5`) or close Crystal, Anchor, Cart, and Mace dive bursts.
- **Grass-Safe UHC Traps & Safe Anchor Visibility:** Fixed `Obby Trap` / `Torture Chamber` Short Grass/Fern support and diagonal eye-to-floor reach, plus `ShapeType.OUTLINE`-first support face checks for `Safe Anchor` / `Crystal`.
- **UI & Version Polish:** Updated Launcher branding badge, sidebar navigation (`10 Suites · 98`), `HUD`, and `WelcomeIntro` badges cleanly to `V4.29`.