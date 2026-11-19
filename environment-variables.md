# Environment variables

The builds include an `environment.sh` file containing preconfigured environment variables. 

## Default configuration
```sh
# $WINE_ROOT is always exported by the launcher.

# Wine & System
export WINEMSYNC=1
export WINEBOOT_HIDE_DIALOG=1
export ROSETTA_ADVERTISE_AVX=1
# export WINEDEBUG=+loaddll

# Graphics & Vulkan
export VK_LOADER_DRIVERS_SELECT=*MoltenVK*
export WINEDLLPATH_PREPEND="$WINE_ROOT/lib/dxmt/wine"
# export CX_APPLEGPTK_LIBD3DSHARED_PATH="$WINE_ROOT/lib/d3dmetal/external/libd3dshared.dylib"

# For Game Launchers
# export USE_DXVK_FOR_LAUNCHER=0
# export CUSTOM_LAUNCHERS="bootstrapper-v2.exe;Paradox Launcher.exe"

# Forces Qt Quick applications to use software rendering (e.g. GOG Galaxy, EA Desktop, Battle.net)
export QMLSCENE_DEVICE=softwarecontext

# MoltenVK Config
export MVK_CONFIG_LOG_LEVEL=1
export MVK_CONFIG_FAST_MATH_ENABLED=0
export MVK_CONFIG_RESUME_LOST_DEVICE=1

# Metal/DXVK
export MTL_HUD_ENABLED=1
# export D3DM_ENABLE_METALFX=1
# export DXVK_HUD=1
# export DXVK_ASYNC=1

# Multimedia
export GST_PLUGIN_SYSTEM_PATH="$WINE_ROOT/lib/GStreamer.framework/Libraries/gstreamer-1.0"
```

These settings provide the default environment configuration, with DXMT as the default Direct3D translation backend.

## Variable Descriptions

### Wine & System

- **WINE_ROOT** - Wine runtime directory. Always exported by the launcher.
- **WINEMSYNC=1** — Enables Wine's MSync synchronization mechanism, where supported by the Wine build.
- **WINEBOOT_HIDE_DIALOG=1** — Suppresses the Wine boot wait dialog.
- **ROSETTA_ADVERTISE_AVX=1** — Advertises AVX instruction support to applications running through Rosetta 2.

### Graphics & Vulkan

- **VK_LOADER_DRIVERS_SELECT=`*MoltenVK*`** — Filters Vulkan driver discovery to manifests matching `*MoltenVK*`, selecting MoltenVK by default. To use KosmicKrisp instead, change the value to `*kosmickrisp*`. Vulkan ICD JSON manifests are automatically discovered from:
  ```text
  Wine * Patched.app/Contents/Resources/wine/share/vulkan/icd.d/
  ```
- **WINEDLLPATH_PREPEND** — Prepends a custom DLL search path to Wine's default DLL search paths, allowing the selected graphics backend to take priority.

    Change its value to select a different backend. When using **DXVK**, make sure `VK_LOADER_DRIVERS_SELECT` is configured to select the corresponding Vulkan driver.

  Available backends:
    - DXMT (default): `$WINE_ROOT/lib/dxmt/wine`
    - DXVK: `$WINE_ROOT/lib/dxvk/wine` (with `VK_LOADER_DRIVERS_SELECT=*MoltenVK*`).
    - D9VK: `$WINE_ROOT/lib/d9vk/wine` (with `VK_LOADER_DRIVERS_SELECT=*kosmickrisp*`).
    - DXVK 3: `$WINE_ROOT/lib/dxvk3/wine` (with `VK_LOADER_DRIVERS_SELECT=*kosmickrisp*`).
  
> [!NOTE] 
> `WINEDLLPATH_PREPEND` is automatically overridden to use **DXVK** for supported game launchers. See [Game Launchers](#game-launchers).

### D3DMetal Support

These builds include patches and a prepared directory structure for supporting Apple's D3DMetal graphics backend. However, the required D3DMetal libraries and framework are not included in the packages and must be provided separately.

The prepared directory structure is:

```
$WINE_ROOT/lib/d3dmetal/
├── external/
└── wine/
    ├── x86_64-windows/
    └── x86_64-unix/
```

- **CX_APPLEGPTK_LIBD3DSHARED_PATH** — Specifies the path to Apple's `libd3dshared.dylib`. The default path is `$WINE_ROOT/lib/d3dmetal/external/libd3dshared.dylib`.

D3DMetal is optional and requires the corresponding Apple components to be provided separately.

### Game Launchers

These builds include patches that automatically use DXVK for known game launchers and additional launchers specified through the `CUSTOM_LAUNCHERS` environment variable (a semicolon-separated list). This is done by overriding `WINEDLLPATH_PREPEND` with `$WINE_ROOT/lib/dxvk/wine`.

The patch includes the following known game launchers:

  - `steamwebhelper.exe`
  - `SocialClubHelper.exe`
  - `upc.exe`
  - `UplayWebCore.exe`
  - `GalaxyClient`
  - `Battle.net.exe`
  - `EADesktop.exe`
  - `EACefSubProcess.exe`
  - `EpicGamesLauncher.exe`
  - `EpicWebHelper.exe`
  - `EOSOverlayRenderer`

**Environment variables:**
- **USE_DXVK_FOR_LAUNCHER=0** — Disables automatic DXVK selection for game launchers.
- **CUSTOM_LAUNCHERS** — Specifies additional executable names to be treated as game launchers (semicolon-separated).

> [!NOTE]
> Metal HUD and DXVK HUD are automatically disabled for all known and custom game launchers regardless of whether automatic DXVK selection is enabled.

### Qt Quick Applications

**QMLSCENE_DEVICE=softwarecontext** — Forces Qt Quick applications to use software rendering instead of hardware acceleration. This is useful for game launchers that use Qt Quick, such as GOG Galaxy, EA Desktop, and Battle.net.

### MoltenVK Configuration

- **MVK_CONFIG_LOG_LEVEL=1** - Sets MoltenVK logging to errors only.
- **MVK_CONFIG_FAST_MATH_ENABLED=0** - Disables fast-math optimizations when compiling Metal shaders.
- **MVK_CONFIG_RESUME_LOST_DEVICE=1** - Enables MoltenVK's device-loss recovery behavior where supported.

### Metal / DXVK

- **MTL_HUD_ENABLED=1** - Enables Apple's Metal performance HUD.
- **D3DM_ENABLE_METALFX=1** - Enables MetalFX support in D3DMetal.
- **DXVK_HUD=1** - Displays DXVK performance and diagnostic information.
- **DXVK_ASYNC=1** - Enables DXVK asynchronous pipeline compilation, where supported.

### Multimedia

**GST_PLUGIN_SYSTEM_PATH** - Specifies the GStreamer plugin directory used for discovering multimedia plugins.
