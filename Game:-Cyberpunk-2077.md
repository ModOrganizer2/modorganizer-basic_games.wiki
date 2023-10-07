[PCGamingWiki](https://www.pcgamingwiki.com/wiki/Cyberpunk_2077)

## Current state

Not all Cyberpunk mods are directly compatible with Mod Organizers virtual file system (USVFS).

In the following "`root`" refers either to game root (install) folder or the `root` folder in mods when using [RootBuilder](https://kezyma.github.io/?p=rootbuilder).


### Compatiblity of mods / frameworks

<table style="empty-cells: hide">
    <thead>
        <tr>
            <th colspan="2"></th>
            <th colspan="2">USVFS support</th>
            <th><a href="https://kezyma.gitdub.io/?p=rootbuilder">RootBuilder</a></th>
        </tr>
        <tr>
            <th>Mod type / framework</th>
            <th>Mod files</th>
            <th>framework</th>
            <th>mods</th>
            <th>or copy to root</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>archive</td>
            <td><code>.archive</code></td>
            <td>&ndash;</td>
            <td>✔️</td>
            <td></td>
        </tr>
        <tr>
            <td><a href="https://www.nexusmods.com/cyberpunk2077/mods/1511">redscript</a></td>
            <td><code>.reds</code></td>
            <td>✔️</td>
            <td>✔️</td>
            <td></td>
        </tr>
        <tr>
            <td><a href="https://www.nexusmods.com/cyberpunk2077/mods/2380">Red4ext</a></td>
            <td><code>.dll</code></td>
            <td>❌</td>
            <td>✔️*</td>
            <td>✔️ framework</td>
        </tr>
        <tr>
            <td><a href="https://www.nexusmods.com/cyberpunk2077/mods/107">Cyber Engine Tweaks (CET)</a></td>
            <td><code>.lua</code></td>
            <td>❌</td>
            <td>❌ 1.26 / ✔️ 1.27 *</td>
            <td>✔️*</td>
        </tr>
        <tr>
            <td><a href="https://www.cyberpunk.net/en/modding-support">RedMod</a></td>
            <td><code>mods/*</code></td>
            <td>❌</td>
            <td>❌</td>
            <td>❌</td>
        </tr>
    </tbody>
</table>
<!--
| Mod type / framework                                                          | Mod files  | USVFS support<br>framework | mods                                 | [RootBuilder](https://kezyma.github.io/?p=rootbuilder)<br>or copy to root |
| ----------------------------------------------------------------------------- | ---------- | -------------------------- | ------------------------------------ | ------------------------------------------------------------------------- |
| archive                                                                       | `.archive` | &ndash;                         | :heavy_check_mark:                   |
| [redscript](https://www.nexusmods.com/cyberpunk2077/mods/1511)                | `.reds`    | :heavy_check_mark:         | :heavy_check_mark:                   |
| [Red4ext](https://www.nexusmods.com/cyberpunk2077/mods/2380)                  | `.dll`     | :x:                        | :heavy_check_mark:*                  | :heavy_check_mark: framework                                              |
| [Cyber Engine Tweaks (CET)](https://www.nexusmods.com/cyberpunk2077/mods/107) | `.lua`     | :x:                        | :x: 1.26 / :heavy_check_mark: 1.27 * | :heavy_check_mark:*                                                       |
| [RedMod](https://www.cyberpunk.net/en/modding-support)                        | `mods/*`   | :x:                        | :x:                                  | :x:                                                                       |
-->

\* Remarks:  

- [Red4ext](https://www.nexusmods.com/cyberpunk2077/mods/2380): Only the framework (2 `.dll` files) need to be copied / hard linked to root, dependent mods work with USVFS then.
  - copy or hard link Red4ext framework (`bin/x64/winmm.dll` and `red4ext/RED4ext.dll`) to `root`
- [Cyber Engine Tweaks (CET)](https://www.nexusmods.com/cyberpunk2077/mods/107):
  - Cyberpunk v2.01, CET &ge;1.27: only CET framework needs to be copies / hard linked into root (all files), mods work with USVFS.
  - Cyberpunk v1.x, CET &le;1.26: is not compatible with USVFS, see [CET issue / PR](/maximegmd/CyberEngineTweaks/pull/877) for details.
- [RedMod](https://www.cyberpunk.net/en/modding-support): requires precompilation of script files before game launch
- [RootBuilder](https://kezyma.github.io/?p=rootbuilder) can be used to automate hard linking / coping into `root`
  - just place the Red4ext & CET framework files in MO2 in under the folder `root`


### Workarounds and RootBuilder config

- Red4ext installation: place framework (`bin/x64/winmm.dll` and `red4ext/RED4ext.dll`) into `root`
    ```
    root/
        x64/winmm.dll
        red4ext/RED4ext.dll
    ```

Cyberpunk v2.01, CET &ge;1.27:
- only (all files) from CET framework itself need to be in `root`
- CET mods can be installed normally in MO2 and work with USVFS (`bin/x64/plugins/cyber_engine_tweaks/mods/`)
- RootBuilder config:
  - Mode: `USVFS + Links` / `Links`<sup>[[1]](#f_links)</sup> / `Copy`
  - Exclusions: `archive/pc/content,setup_redlauncher.exe,tools`
  - (Link extensions: `dll,exe`)
  - Check `Backup`, `Cache`, `Autobuild` and `Redirect`

Cyberpunk v1.x, CET &le;1.26:
- all files from CET framework and CET mods need to be in `root`
- RootBuilder config:
  - Mode: `Links`<sup>[[1]](#f_links)</sup> / `Copy` (not `USVFS`!)
  - Exclusions: `archive/pc/content,setup_redlauncher.exe,tools`
  - Check `Backup`, `Cache`, `Autobuild` and `Redirect`

<a name="f_links">1</a>: `Links` = hard links only mode is available with RootBuilder &ge;4.5


### WIP: support plugin upgrade

An update to MOs Cyberpunk support plugin is work in progress:  
Cyberpunk support plugin with auto mod installation etc: [Pull request #105](../../pull/105)


## Version Changelog:

- MO v2.4.0: Added initial plugin
