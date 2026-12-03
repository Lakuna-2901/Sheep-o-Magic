# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([DevPieter/Sheep-o-Magic](https://github.com/DevPieter/Sheep-o-Magic)) and in this fork's git history.

## [1.0-lakuna.2] — 2026-12-03

Unofficial port of [DevPieter/Sheep-o-Magic](https://github.com/DevPieter/Sheep-o-Magic) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Maven build added (original Eclipse layout kept); Paper API 1.21.1; Java 21.
- EntityType.FIREWORK -> FIREWORK_ROCKET; Particle.REDSTONE -> DUST; lang3 dependency declared explicitly.
- 1.0-lakuna.2: fixed a config-key mismatch so the regeneration effect is actually applied.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
