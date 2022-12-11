[PCGamingWiki](https://www.pcgamingwiki.com/wiki/Valheim)

### Features
- Support for most mods (and frameworks), including simple archive installation (`ModDataChecker`) via MO2 for:
  - [BepInEx](https://valheim.thunderstore.io/package/denikson/BepInExPack_Valheim/) (`*.dll`)
  - [InSlimVML](https://www.nexusmods.com/valheim/mods/21) (`*_VML.dll`)
  - AdvancedBuilder (`*.vbuild`)
  - [Custom Textures](https://www.nexusmods.com/valheim/mods/48) (`*.png`)
- Overwrite config sync: identifies config files created by BepInEx and syncs them to the corresponding mod (can be disabled via setting).
- Savegames: list & profile support

### Troubleshooting
- [Valheim Plus](https://www.nexusmods.com/valheim/mods/4): World not loading, with error including
  ```log
  TypeLoadException: VTable setup of type Jotunn.Managers.SynchronizationManager+PeerInfoBlockingSocket failed
  ```
  **Fix:** install [Jotunn](https://www.nexusmods.com/valheim/mods/1138)

### Version Changelog:
* MO v2.4.3: Added plugin