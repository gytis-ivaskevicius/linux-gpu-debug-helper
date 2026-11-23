`<languages/>`{=html} `<translate>`{=html}
`<tvar name=steam>`{=html}[Steam](https://store.steampowered.com/)`</tvar>`{=html} is a digital distribution platform
for video games, offering a vast library for purchase, download, and management. On NixOS, Steam is generally easy to
install and use, often working \"out-of-the-box\". It supports running many Windows games on Linux through its
compatibility layer, `<tvar name=proton>`{=html}[Proton](#Proton "Proton"){.wikilink}`</tvar>`{=html}.[^1]

## Installation

#### Shell

To temporarily use Steam-related tools like `steam-run` (for FHS environments) or `steamcmd` (for server management or
tools like steam-tui setup) in a shell environment, you can run: `</translate>`{=html}

``` console
$ nix-shell -p steam-run # For FHS environment
$ nix-shell -p steamcmd  # For steamcmd
```

`<translate>`{=html} This provides the tools in your current shell without adding them to your system configuration. For
`steamcmd` to work correctly for some tasks (like initializing for steam-tui), you might need to run it once to generate
necessary files, as shown in the [ steam-tui section](<tvar_name=1>#steam-tui</tvar> " steam-tui section"){.wikilink}.

#### System setup {#system_setup}

To install the `<tvar name=steam>`{=html}[Steam](Special:MyLanguage/Steam "Steam"){.wikilink}`</tvar>`{=html} package
and enable all the system options necessary to allow it to run, add the following to your system configuration:
`</translate>`{=html}

```{=mediawiki}
{{file|3=<nowiki>
programs.steam = {
  enable = true;
};

# Optional: If you encounter amdgpu issues with newer kernels (e.g., 6.10+ reported issues),
# you might consider using the LTS kernel or a known stable version.
# boot.kernelPackages = pkgs.linuxPackages; # Example for LTS
</nowiki>|name=/etc/nixos/configuration.nix|lang=nix}}
```
`<translate>`{=html} \[`<tvar name=link>`{=html}<https://news.ycombinator.com/item?id=41549030>`</tvar>`{=html} Anecdata
on kernel 6.10 issues\] `</translate>`{=html}

```{=mediawiki}
{{note|1=<translate><!--T:61--> Enabling <tvar name=steam>[[Special:MyLanguage/Steam|Steam]]</tvar> installs several [[<tvar name=1>Special:MyLanguage/unfree software</tvar>|unfree packages]]. If you are using <code>allowUnfreePredicate</code> you will need to ensure that your configurations permit all of them.</translate>

<syntaxhighlight lang="nix">
  nixpkgs.config.allowUnfreePredicate = pkg: builtins.elem (lib.getName pkg) [
    "steam"
    "steam-unwrapped"
  ];
</syntaxhighlight>}}
```
`<translate>`{=html}

## Configuration

Basic Steam features can be enabled directly within the
`<tvar name=steam_option>`{=html}`{{nixos:option|programs.steam}}`{=mediawiki}`</tvar>`{=html} attribute set:
`</translate>`{=html}

```{=mediawiki}
{{file|3=<nowiki>
programs.steam = {
  enable = true; # Master switch, already covered in installation
  remotePlay.openFirewall = true;  # Open ports in the firewall for Steam Remote Play
  dedicatedServer.openFirewall = true; # Open ports for Source Dedicated Server hosting
  # Other general flags if available can be set here.
};
</nowiki>|name=/etc/nixos/configuration.nix|lang=nix}}
```
```{=mediawiki}
{{note|<translate><!--T:11--> If you are using a Steam Controller or a Valve Index, Steam hardware support is implicitly enabled by <code>programs.steam.enable {{=}}
```
true;`</code>`{=html} which sets
`<tvar name=steam_hardware_option>`{=html}`{{nixos:option|hardware.steam-hardware.enable}}`{=mediawiki}`</tvar>`{=html}
to true.`</translate>`{=html}}}

```{=mediawiki}
{{note|<translate><!--T:67--> If you are using the Steam Controller released in 2026, the Steam client has an additional dependency on hidapi, needed to correctly communicate with the controller. If you are seeing repeated errors about failed firmware updates, this is likely why. You can add the dependency directly to the Steam environment like so: <code>programs.steam.extraPackages {{=}}
```
\[pkgs.hidapi\];`</code>`{=html}`</translate>`{=html}}}

`<translate>`{=html}

## Tips and tricks {#tips_and_tricks}

### Improving Performance {#improving_performance}

You can utilize `<tvar name=gamemode>`{=html}[GameMode](https://github.com/FeralInteractive/gamemode)`</tvar>`{=html}, a
combination of a library and daemon for Linux that allows games to request a set of optimizations to be temporarily
applied to the host operating system and/or a game process. `</translate>`{=html}

``` nixos
programs.gamemode.enable = true;
```

`<translate>`{=html}

### Gamescope Compositor / \"Boot to Steam Deck\" {#gamescope_compositor_boot_to_steam_deck}

Gamescope can function as a minimal desktop environment, meaning you can launch it from a TTY and have an experience
very similar to the Steam Deck hardware console. `</translate>`{=html}

``` nix
# Clean Quiet Boot
boot = {
  kernelParams = [
    "quiet"
    "splash"
    "console=/dev/null"
  ];
  plymouth.enable = true;
};

programs = {
  gamescope = {
    enable = true;
    capSysNice = true;
  };
  steam.gamescopeSession.enable = true;
};

# Gamescope Auto Boot from TTY (example)
services = {
  xserver.enable = false; # Assuming no other Xserver needed
  getty.autologinUser = <"USERNAME_HERE">;
  greetd = {
    enable = true;
    settings = {
      default_session = {
        command = "${lib.getExe pkgs.gamescope} -W 1920 -H 1080 -f -e --xwayland-count 2 --hdr-enabled --hdr-itm-enabled -- steam -pipewire-dmabuf -gamepadui -steamdeck -steamos3 > /dev/null 2>&1";
        user = <"USERNAME HERE">;
      };
    };
  };
};
```

`<translate>`{=html}

### Gamescope HDR {#gamescope_hdr}

In order for HDR to work within gamescope, you might need to separately enable the `enableWsi` option
`</translate>`{=html}

``` nix
programs.gamescope = {
  enable = true;
  enableWsi = true;
  capSysNice = false;
};
```

`<translate>`{=html} Additionally, it may be necessary to force HDR in gamescope with the argument
`--hdr-debug-force-output` when configuring your game\'s launch options in steam (see the example below).
`</translate>`{=html}

``` bash
gamescope -W 3840 -H 2160 -r 120 -f --adaptive-sync --hdr-enabled --hdr-debug-force-output --mangoapp -- %command%
```

`<translate>`{=html}

### steam-tui {#steam_tui}

If you want the steam-tui client, you\'ll have to install it. It relies on `steamcmd` being set up, so you\'ll need to
run `steamcmd` once to generate the necessary configuration files. First, ensure `steamcmd` is available (e.g., via
`nix-shell -p steamcmd` or by adding it to `environment.systemPackages`), then run: `</translate>`{=html}

``` bash
steamcmd +quit # This initializes steamcmd's directory structure
```

`<translate>`{=html} Then install and run `steam-tui`. You may need to log in within `steamcmd` first if `steam-tui` has
issues: `</translate>`{=html}

``` bash
# (Inside steamcmd prompt, if needed for full login before steam-tui)
# login <username> <password> <steam_2fa_code>
# quit
```

`<translate>`{=html} After setup, `steam-tui` (if installed e.g. via `home.packages` or `environment.systemPackages`)
should start fine.

### FHS environment only {#fhs_environment_only}

To run proprietary games or software downloaded from the internet that expect a typical Linux Filesystem Hierarchy
Standard (FHS), you can use `steam-run`. This provides an FHS-like environment without needing to patch the software.
Note that this is not necessary for clients installed from Nixpkgs (like Minigalaxy or Itch), which already use the FHS
environment as needed. There are two options to make `steam-run` available: 1. Install `steam-run` system-wide or
user-specifically: `</translate>`{=html}

``` nix
# In /etc/nixos/configuration.nix
environment.systemPackages = with pkgs; [
  steam-run
];
```

`<translate>`{=html} 2. If you need more flexibility or want to use an overridden Steam package\'s FHS environment:
`</translate>`{=html}

``` nix
# In /etc/nixos/configuration.nix
environment.systemPackages = with pkgs; [
  (steam.override { /* Your overrides here */ }).run
];
```

`<translate>`{=html}

### Proton

You should be able to play most Windows games using Proton. If a game has a native Linux version that causes issues on
NixOS, you can force the use of Proton by selecting a specific Proton version in the game\'s compatibility settings in
Steam.

By default, Steam also looks for custom Proton versions in `~/.steam/root/compatibilitytools.d`. The environment
variable `STEAM_EXTRA_COMPAT_TOOLS_PATHS` can be set to add other search paths.

Declarative install of custom Proton versions (e.g. GE-Proton): `</translate>`{=html}

``` nix
programs.steam.extraCompatPackages = with pkgs; [
  proton-ge-bin
];
```

`<translate>`{=html} Manual management of multiple Proton versions can be done with ProtonUp-Qt: `</translate>`{=html}

``` nix
environment.systemPackages = with pkgs; [
  protonup-qt
];
```

`<translate>`{=html}

#### Proton User Settings {#proton_user_settings}

Additionally, you are able to modify proton\'s `user_settings.py` variables through the package, refer to your proton
version\'s documentation for available variables. Variables already set in the environment, for example in a game\'s
launch options, take precedence. `</translate>`{=html}

``` nix
programs.steam.extraCompatPackages = [
  (pkgs.proton-ge-bin.overrideAttrs {
    userSettings = {
      PROTON_LOG = "1";
      DXVK_HUD = "devinfo,fps";
    };
  })
];
```

`<translate>`{=html}

### Overriding the Steam package {#overriding_the_steam_package}

In some cases, you may need to override the default Steam package to provide missing dependencies or modify its build.
Use the `programs.steam.package` option for this. Steam on NixOS runs many games in an FHS environment, but the Steam
client itself or certain tools might need extra libraries.

Example: Adding Bumblebee and Primus (for NVIDIA Optimus): `</translate>`{=html}

``` nix
programs.steam.package = pkgs.steam.override {
  extraPkgs = pkgs': with pkgs'; [ bumblebee primus ];
};

# For 32-bit applications with Steam, if using steamFull:
# programs.steam.package = pkgs.steamFull.override { extraPkgs = pkgs': with pkgs'; [ bumblebee primus ]; };
```

`<translate>`{=html} Example: Adding Xorg libraries for Gamescope (when used within Steam): `</translate>`{=html}

``` nix
programs.steam.package = pkgs.steam.override {
  extraPkgs = pkgs': with pkgs'; [
    libXcursor
    libXi
    libXinerama
    libXScrnSaver
    libpng
    libpulseaudio
    libvorbis
    stdenv.cc.cc.lib # Provides libstdc++.so.6
    libkrb5
    keyutils
    # Add other libraries as needed
  ];
};
```

`<translate>`{=html}

### Fix missing icons for games in GNOME dock and activities overview {#fix_missing_icons_for_games_in_gnome_dock_and_activities_overview}

GNOME uses the window class to determine the icon associated with a window. Steam currently doesn\'t set the required
key for this in its .desktop files[^2], but you can fix this manually by editing the `StartupWMClass` key for each
game\'s .desktop file, found under `~/.local/share/applications/`.

For games running through Proton, the value should be `steam_app_``<game_id>`{=html} (where `<game_id>`{=html} matches
the value after <steam://rungameid/> on the `Exec` line). To automate this with `<tvar name=hm>`{=html}[Home
Manager](Special:MyLanguage/Home_Manager "Home Manager"){.wikilink}`</tvar>`{=html} (executed on every rebuild):
`</translate>`{=html}

``` nix
home.activation.fixSteamIcons = lib.hm.dag.entryAfter [ "writeBoundary" ] ''
  for f in ~/.local/share/applications/*.desktop; do
    id=$(grep -Eo 'steam://rungameid/[0-9]+' "$f" | sed 's#.*/##') || true
    [ -n "$id" ] || continue
    last=$(tail -n1 "$f" || true)
    want="StartupWMClass=steam_app_$id"
    [ "$last" = "$want" ] || echo "$want" >> "$f"
  done
'';
```

`<translate>`{=html} For games running natively, the value should match the game\'s main executable.

For example, the modified .desktop file for Valheim looks like this: `</translate>`{=html}

``` desktop
[Desktop Entry]
Name=Valheim
Comment=Play this game on Steam
Exec=steam steam://rungameid/892970
Icon=steam_icon_892970
Terminal=false
Type=Application
Categories=Game;
StartupWMClass=valheim.x86_64
```

`<translate>`{=html}

## Troubleshooting

For all issues: first run `steam -dev -console` through the terminal and read the output.

### Steam fails to start. What do I do? {#steam_fails_to_start._what_do_i_do}

One common issue preventing steam from being able to start, at least on `x86-64` platforms, is not having the following
options enabled in your `/etc/nixos/hardware-configuration.nix`: `</translate>`{=html}

``` nix
 {
   hardware.graphics.enable = true;
   hardware.graphics.enable32Bit = true;
 }
```

`<translate>`{=html} If you have those options set (or 32-bit isn\'t applicable to your system/platform) and still
can\'t run steam, then run `strace steam -dev -console 2> steam.logs` in the terminal. If `strace` is not installed,
temporarily install it using `nix-shell -p strace` or `nix run nixpkgs#strace -- steam -dev -console 2> steam.logs` (if
using Flakes). After that, create a bug report.

### Steam is not updated {#steam_is_not_updated}

When you restart Steam after an update, it starts the old version.
(`<tvar name=issue>`{=html}[#181904](https://github.com/NixOS/nixpkgs/issues/181904)`</tvar>`{=html}) A workaround is to
remove the user files in `/home/<USER>/.local/share/Steam/userdata`. This can be done with
`rm -rf /home/<USER>/.local/share/Steam/userdata` in the terminal or with your file manager. After that, Steam can be
set up again by restarting.

### Game fails to start {#game_fails_to_start}

Games may fail to start because they lack dependencies (this should be added to the script, for now), or because they
cannot be patched. The steps to launch a game directly are:

- Patch the script/binary if you can
- Add a file named steam_appid.txt in the binary folder, with the appid as contents (it can be found in the stdout from
  steam)
- Using the LD_LIBRARY_PATH from the nix/store steam script, with some additions, launch the game binary

`</translate>`{=html}

``` bash
LD_LIBRARY_PATH=~/.steam/bin32:$LD_LIBRARY_PATH:/nix/store/pfsa... blabla ...curl-7.29.0/lib:. ./Osmos.bin32 (if you could not patchelf the game, call ld.so directly with the binary as parameter)
```

`<translate>`{=html} Note: If a game gets stuck on Installing scripts, check for a DXSETUP.EXE process and run it
manually, then restart the game launch.

#### Changing the driver on AMD GPUs `<tvar name=comment>`{=html} `</tvar>`{=html} {#changing_the_driver_on_amd_gpus}

`</translate>`{=html}

```{=mediawiki}
{{note|<translate><!--T:66--> This is not recommended because radv drivers tend to perform better and are generally more stable than amdvlk.</translate>}}
```
`<translate>`{=html} Sometimes, changing the driver on AMD GPUs helps. To try this, first, install multiple drivers such
as radv and amdvlk: `</translate>`{=html}

``` nix
hardware.graphics = {
  ## radv: an open-source Vulkan driver from freedesktop
  enable32Bit = true;

  ## amdvlk: an open-source Vulkan driver from AMD
  extraPackages = [ pkgs.amdvlk ];
  extraPackages32 = [ pkgs.driversi686Linux.amdvlk ];
};
```

`<translate>`{=html} In the presence of both drivers,
`<tvar name=steam>`{=html}[Steam](Special:MyLanguage/Steam "Steam"){.wikilink}`</tvar>`{=html} will default to amdvlk.
The amdvlk driver can be considered more correct regarding Vulkan specification implementation, but less performant than
radv. However, this tradeoff between correctness and performance can sometimes make or break the gaming experience.

To \"reset\" your driver to radv when both radv and amdvlk are installed, set either `AMD_VULKAN_ICD = "RADV"` or
`VK_ICD_FILENAMES = "/run/opengl-driver/share/vulkan/icd.d/radeon_icd.x86_64.json"` environment variable. For example,
if you start `<tvar name=steam>`{=html}[Steam](Special:MyLanguage/Steam "Steam"){.wikilink}`</tvar>`{=html} from the
shell, you can enable radv for the current session by running `AMD_VULKAN_ICD="RADV" steam`. If you are unsure which
driver you currently use, you can launch a game with [MangoHud](https://github.com/flightlessmango/MangoHud) enabled,
which has the capability to show what driver is currently in use.

### SteamVR

The setcap issue at SteamVR start can be fixed with:
`sudo setcap CAP_SYS_NICE+ep ~/.local/share/Steam/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher`

The [Steam Frame](<tvar_name=1>Special:MyLanguage/Steam_Frame</tvar> "Steam Frame"){.wikilink} headset is discovered
through these Remote Play ports. See [Steam
Frame](<tvar_name=1>Special:MyLanguage/Steam_Frame</tvar> "Steam Frame"){.wikilink}.

### Gamescope fails to launch when used within Steam {#gamescope_fails_to_launch_when_used_within_steam}

Gamescope runs into an error when it starts with the wrong GPU, to fix this determine the Vulkan ID with:
`vulkaninfo --summary` and add `--prefer-vk-device `**`$vendorID`**`:`**`$deviceID`** from the output of the previous
command.

Gamescope may fail to start due to missing Xorg libraries.
(`<tvar name=issue>`{=html}[#214275](https://github.com/NixOS/nixpkgs/issues/214275)`</tvar>`{=html}) To resolve this
override the steam package to add them: `</translate>`{=html}

``` nix
programs.steam.package = pkgs.steam.override {
  extraPkgs = pkgs': with pkgs'; [
    libXcursor
    libXi
    libXinerama
    libXScrnSaver
    libpng
    libpulseaudio
    libvorbis
    stdenv.cc.cc.lib # Provides libstdc++.so.6
    libkrb5
    keyutils
    # Add other libraries as needed
  ];
};
```

`<translate>`{=html}

### Udev rules for additional Gamepads {#udev_rules_for_additional_gamepads}

In specific scenarios gamepads, might require some additional configuration in order to function properly in the form of
udev rules. This can be achieved with `services.udev.extraRules`.

The following example is for the 8bitdo Ultimate Bluetooth controller, different controllers will require knowledge of
the vendor and product ID for the device: `</translate>`{=html}

``` nix
  services.udev.extraRules = ''
    SUBSYSTEM=="input", ATTRS{idVendor}=="2dc8", ATTRS{idProduct}=="3106", MODE="0660", GROUP="input"
  '';
```

`<translate>`{=html} To find the vendor and product ID of a device
`<tvar name=usbutils>`{=html}[usbutils](https://search.nixos.org/packages?channel=unstable&show=usbutils&from=0&size=50&sort=relevance&type=packages&query=usbutils)`</tvar>`{=html}
might be useful

### Steam controller mouse input issues {#steam_controller_mouse_input_issues}

Mouse input on the controller may fail to take control of the visual cursor. In this instance, the input is still
registered, but the cursor does not move. A fix for this is to preload Steam with extest. The Steam package already has
an option for it: `</translate>`{=html}

``` nix
  programs.steam = {
    extest.enable = true;
  };
```

`<translate>`{=html}

### Tiny mouse cursor {#tiny_mouse_cursor}

The Steam client window (`steamwebhelper`) runs inside Steam\'s pressure-vessel container, which cannot see
`/run/current-system/sw/share/icons`, where NixOS installs cursor themes. Because Steam finds no cursor theme, it falls
back to the fixed-size X11 core cursor. This becomes noticeable when Xwayland clients are not upscaled by the
compositor, for example on GNOME with the `xwayland-native-scaling` experimental feature enabled, where the cursor
appears very small on a HiDPI screen.

`/nix/store` is visible inside the container, so you can fix this by adding a cursor theme from the store to Steam\'s
`XCURSOR_PATH`. Replace `adwaita-icon-theme` with the package that provides your cursor theme: `</translate>`{=html}

``` nix
programs.steam.package = pkgs.steam.override {
  extraProfile = ''
    export XCURSOR_PATH="${pkgs.adwaita-icon-theme}/share/icons''${XCURSOR_PATH:+:$XCURSOR_PATH}"
  '';
};
```

`<translate>`{=html}

### Known issues {#known_issues}

\"Project Zomboid\" may report \"couldn\'t determine 32/64 bit of java\". This is not related to java at all, it carries
its own outdated java binary that refuses to start if path contains non-Latin characters. Check for errors by directly
starting local java binary within `steam-run bash`.

Resetting your password through the
`<tvar name=steam>`{=html}[Steam](Special:MyLanguage/Steam "Steam"){.wikilink}`</tvar>`{=html} app may fail at the
CAPTCHA step repeatedly, with
`<tvar name=steam>`{=html}[Steam](Special:MyLanguage/Steam "Steam"){.wikilink}`</tvar>`{=html} itself reporting that the
CAPTCHA was not correct, even though the CAPTCHA UI shows success. Resetting password through the
`<tvar name=steam>`{=html}[Steam](Special:MyLanguage/Steam "Steam"){.wikilink}`</tvar>`{=html} website should work
around that.

## References

`</translate>`{=html}

[Category:Applications](Category:Applications "Category:Applications"){.wikilink}
[Category:Gaming](Category:Gaming "Category:Gaming"){.wikilink}

[^1]: <https://store.steampowered.com/>

[^2]: <https://github.com/ValveSoftware/steam-for-linux/issues/12207>
