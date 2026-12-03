[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/K3K05621Y)
<br>
# Sheep o' Magic (for Spigot)

<p align="center">
<img src="https://img.shields.io/static/v1?label=Made%20With&message=%E2%9D%A4&color=red"/>
<img src="https://img.shields.io/static/v1?label=By&message=DevPieter&color=blueviolet"/>
</p>

# About

Sheep o' Magic is a fun [spigot](https://www.spigotmc.org/) plugin  that makes sheep use their inner magic.

<img src="https://github.com/DevPieter/Sheep-o-Magic/raw/main/img/icon.png"/>
<br>

# Video

[![Alt text](https://img.youtube.com/vi/xiQm4RWWB64/0.jpg)](https://www.youtube.com/watch?v=xiQm4RWWB64)

# Tested Versions

<p align="center"> 
<img src="https://img.shields.io/static/v1?label=Minecraft&message=1.21.x&color=success" alt="Minecraft"/>
</p>

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [DevPieter/Sheep-o-Magic](https://github.com/DevPieter/Sheep-o-Magic). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **1.0-lakuna.2** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Maven build added (original Eclipse layout kept); Paper API 1.21.1; Java 21.
- EntityType.FIREWORK -> FIREWORK_ROCKET; Particle.REDSTONE -> DUST; lang3 dependency declared explicitly.
- 1.0-lakuna.2: fixed a config-key mismatch so the regeneration effect is actually applied.
