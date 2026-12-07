# Vix V4.30 Releases

Official binary feed for Vix V4 (`4.30.0.0`).

- **Version:** `V4.30` (`4.30.0.0`)
- **JAR (`Aurora-Ghost-Injector.jar`):** `version.txt` (`79691ca19153a5ef43f767022fbc57cea215b6db73210a933205ae72c0203b8c`)
- **Launcher (`Vix.exe`):** `exe_version.txt` (`5bd73da3da1863644de02b5a1cdd0a149fc80b316d8404d2c49f34be4a8304d7`)

## Highlights (V4.30)
- **Marlowww HitCrystal V2:** Ping-tolerant 340ms Sword/Axe/Mace hit tracker + same-tick `onEndClientTick` stage transitions & Sword cooldown pre-charge.
- **RotationArbiter Lock-On & Any-Face Crystal:** Replaced mouse-cancelled glide with `RotationArbiter` lock-on (`76-98` speed), Short Grass / Fern replaceable Obsidian support, any-face End Crystal placement & lower-face unoccluded D-Tap aim.
- **Guaranteed 3.0m Crystal Break Reach:** Enforces `<= 2.94m` break distance inside `findHitCrystalObbySpot`, smart knockback-apex detonation before the opponent drops behind Obsidian or shields, and flush floor scoring.