# MyWebradio 1.4.4.999 for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/plugins/music/mywebradio
- Original author(s): BigGranu
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Compatibility port of MyWebradio: no source code was publicly available; the original plugin binary from the upstream package is redistributed unchanged except for the assembly-level `CompatibleVersion("1.39.0.0")` attribute added with Mono.Cecil.

| Item | Value |
|---|---|
| Version | 1.4.4.999 |
| Package | `MyWebradio-1.4.4.999.mpe1` |
| Target | MediaPortal 1.39 / .NET Framework 4.x CLR |
| Verification | x86 (32-bit) client loads `MyWebradio.dll` 1.4.4.0 and registers `MyWebradio`; the DLL is 32BITREQUIRED and cannot load in the x64 client |
| Extension GUID | `ce305462-a18d-4e6a-8802-225245143ad9` |

- x86-only binary (32BITREQUIRED); use with MediaPortal 1.39 x86.
- Package includes the original station list `MyWebradioSender.xml`, Titan/DefaultWide skins and hover image.
