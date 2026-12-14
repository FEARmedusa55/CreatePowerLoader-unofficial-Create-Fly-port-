> [!IMPORTANT]
> **This is an unofficial Minecraft 26.3 (Fabric / Create Fly) port, made with AI.**
> The porting work (code changes, data conversion and test runs) was done by **Claude**, an AI model by
> Anthropic, directed by the owner of this repository. Treat the code as AI-written: it has not had a
> line-by-line human review.
>
> It is not made or endorsed by the original authors. Please report problems with this port here, not to them.
>
> - **Started from:** [Ibatic/create_fly_power_loader](https://github.com/Ibatic/create_fly_power_loader) (Minecraft 26.2), a port of [hlysine/create_power_loader](https://github.com/hlysine/create_power_loader)
> - **Changes:** moved to 26.3 and Create Fly 6.0.9-3; fixed loader parts that did not draw
> - **Testing:** chunk loading checked on a test server; the owner has tried it in game
> - **Art:** the original mod's. No texture matched Create's in a pixel check.
> - **License:** MIT, as before (see `LICENSE`)
> - **Modified:** December 2026

<div align="center">

<img src="https://github.com/user-attachments/assets/adad0c7e-d871-4870-b325-65a5a1e4b3d6" width="120">

# Create Fly: Power Loader

<p>
  <a href="https://modrinth.com/mod/create-fly-power-loader">
    <img src="https://img.shields.io/badge/Modrinth-20232a?style=for-the-badge&logo=modrinth&logoColor=1BD96A" alt="Modrinth">
  </a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/create-fly-power-loader">
    <img src="https://img.shields.io/badge/CurseForge-20232a?style=for-the-badge&logo=curseforge&logoColor=F16436" alt="CurseForge">
  </a>
</p>

<div align="left">


## Info
A from-scratch Fabric port of [hlysine/create_power_loader](https://github.com/hlysine/create_power_loader), rebuilt against [Create Fly](https://github.com/ZurrTum/Create-Fly) for Minecraft.

Adds mechanical chunk loaders for Create Fly:
- Andesite Chunk Loader (single chunk, static or contraption-mounted).
- Brass Chunk Loader (configurable radius via block slider, works while attached to trains or train stations). 
- Both loaders are powered by capturing a Ghast inside them and by required RPM (Rotations Per Minute).

### Credits
All credit for the original design and content goes to [hlysine](https://github.com/hlysine).

## Building

Requires a local copy of the `create-fly` jar placed in `libs/` (not included in this repo). See `build.gradle` for the expected dependency name.

```
./gradlew build
```

<img width="2560" height="1351" alt="2026-08-27_01 35 54" src="https://github.com/user-attachments/assets/277b6731-abe3-47cd-8287-f90d24a64b3d" />

## License

MIT — see [LICENSE](LICENSE).
