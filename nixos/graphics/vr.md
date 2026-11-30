`<translate>`{=html}

## Monado

[Monado](https://monado.freedesktop.org/) is an open source OpenXR runtime. It offers support for a variety of hardware
using its built-in drivers and can be used to run any OpenXR and, with the help of OpenComposite, most OpenVR
applications.

Monado can be configured using its NixOS options `{{Nixos:option|services.monado.enable}}`{=mediawiki}:
`</translate>`{=html}

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=services.monado = {
  enable = true;
  defaultRuntime = true; # Register as default OpenXR runtime
};}}
```
`<translate>`{=html} In order to configure Monado, you might want to add additional environment variables:
`</translate>`{=html}

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=systemd.user.services.monado.environment = {
  STEAMVR_LH_ENABLE = "1";
  XRT_COMPOSITOR_COMPUTE = "1";
};}}
```
`<translate>`{=html} Once configured, Monado can be started and stopped in a [systemd](systemd "systemd"){.wikilink}
user session.

For example, the following commands will start Monado and then follow its log output: `</translate>`{=html}

```{=mediawiki}
{{Commands|
$ systemctl --user start monado.service
$ journalctl --user --follow --unit monado.service
}}
```
`<translate>`{=html}

### Hand Tracking {#hand_tracking}

You may notice that running `monado-services` will fail due to the lack of hand tracking data. There are 2 ways to
remedy this, either disable hand tracking altogether, or download the hand tracking data.

To disable hand tracking, modify the environment variable to include `WMR_HANDTRACKING = "0";`, so that it will look
like this. `</translate>`{=html}

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=systemd.user.services.monado.environment = {
  STEAMVR_LH_ENABLE = "1";
  XRT_COMPOSITOR_COMPUTE = "1";
  WMR_HANDTRACKING = "0";
};}}
```
`<translate>`{=html} To get hand tracking to work, you require `git-lfs` to be enabled. The standard way of enabling
`git-lfs` is through the configuration below `</translate>`{=html}

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=programs.git = {
  enable = true;
  lfs.enable = true;
};}}
```
`<translate>`{=html} After making sure `git-lfs` is enabled, run these commands and restart `monado-service`
`</translate>`{=html}

```{=mediawiki}
{{Commands|
$ mkdir -p ~/.local/share/monado
$ cd ~/.local/share/monado
$ git clone https://gitlab.freedesktop.org/monado/utilities/hand-tracking-models
}}
```
`<translate>`{=html} For further information about available environment variables and tweaks, read the [Linux VR
Adventures wiki](https://lvra.gitlab.io/docs/fossvr/monado/) and the [Monado documentation about environment
variables](https://monado.freedesktop.org/getting-started.html#environment-variables)

## OpenComposite

Note: OpenComposite is unmaintained. We recommend using [xrizer](https://github.com/Supreeeme/xrizer) instead.

[OpenComposite](https://gitlab.com/znixian/OpenOVR) is a compatibility layer for running OpenVR applications on an
OpenXR runtime like Monado. It is comparable to tools like DXVK or vkd3d, but for translating OpenVR calls to OpenXR.

In order to run OpenVR games on anything other than SteamVR, you need to configure the OpenVR runtime path defined in
`~/.config/openvr/openvrpaths.vrpath`. A reliable way to do this is to use [Home
Manager](Home_Manager "Home Manager"){.wikilink} to create this file. `</translate>`{=html}

```{=mediawiki}
{{Warning|<translate><!--T:14--> Older versions of Proton will always query the current OpenVR and OpenXR runtime. If you use OpenComposite, and it fails to initialize an OpenXR context, Proton will fail to launch. A workaround is to delete the ~/.config/openvr/openvrpaths.vrpath file and then retry launching the game.</translate>}}
```
`<translate>`{=html} If this file is not set to read-only, SteamVR will add its runtime path back, hence the use for
Home Manager.

An example configuration for enabling OpenComposite may look like this: `</translate>`{=html}

```{=mediawiki}
{{file|~/.config/home-manager/home.nix|nix|3=# For Monado:
xdg.configFile."openxr/1/active_runtime.json".source = "${pkgs.monado}/share/openxr/1/openxr_monado.json";

# For WiVRn v0.22 and below:
xdg.configFile."openxr/1/active_runtime.json".source = "${pkgs.wivrn}/share/openxr/1/openxr_wivrn.json";

xdg.configFile."openvr/openvrpaths.vrpath".text = ''
  {
    "config" :
    [
      "${config.xdg.dataHome}/Steam/config"
    ],
    "external_drivers" : null,
    "jsonid" : "vrpathreg",
    "log" :
    [
      "${config.xdg.dataHome}/Steam/logs"
    ],
    "runtime" :
    [
      "${pkgs.opencomposite}/lib/opencomposite"
    ],
    "version" : 1
  }
'';}}
```
`<translate>`{=html} If you are planning to play any OpenVR game on Steam or OpenXR games through Proton, you will have
to use OpenComposite in this manner. In most cases you also have to allow access to the socket path of your OpenXR
runtime to Steam\'s runtime, by using the following launch options for XR applications on Steam:
`env PRESSURE_VESSEL_FILESYSTEMS_RW=$XDG_RUNTIME_DIR/monado_comp_ipc %command%`. This example is for Monado, while other
XR runtimes might differ.

## WiVRn

WiVRn is an OpenXR streaming application built around Monado. It wirelessly connects a standalone VR headset to a Linux
computer. If your headset is not wireless, look at [Monado](VR#Monado "Monado"){.wikilink} instead. Example usage of the
WiVRn module: `</translate>`{=html}

```{=mediawiki}
{{Warning|<translate><!--T:42--> As of WiVRn version 0.23, WiVRn now manages the opencomposite paths itself. Only use the above opencomposite configuration when using versions below v0.23.</translate>}}
```
```{=mediawiki}
{{File|/etc/nixos/configuration.nix|nix|3=services.wivrn = {
  enable = true;
  openFirewall = true;

  # Run WiVRn as a systemd service on startup
  autoStart = true;

  # If you're running this with an nVidia GPU and want to use GPU Encoding (and don't otherwise have CUDA enabled system wide), you need to override the cudaSupport variable.
  package = (pkgs.wivrn.override { cudaSupport = true; });

  # You should use the default configuration (which is no configuration), as that works the best out of the box.
  # However, if you need to configure something see https://github.com/WiVRn/WiVRn/blob/master/docs/configuration.md for configuration options and https://mynixos.com/nixpkgs/option/services.wivrn.config.json for an example configuration.
};|name=configuration.nix|lang=nix}}
```
`<translate>`{=html} Like Monado, you will also have to add the launch argument for WiVRn to allow access to the socket:
`PRESSURE_VESSEL_FILESYSTEMS_RW=$XDG_RUNTIME_DIR/wivrn/comp_ipc %command%`

## Envision

Envision is an orchestrator for the FOSS VR stack. It handles the building and configuration of Monado, WiVRn,
OpenComposite, and other utilities of the FOSS VR stack such as the Lighthouse driver, OpenHMD, Survive, and WMR. You
can enable it with the Envision module: `</translate>`{=html}

```{=mediawiki}
{{File|/etc/nixos/configuration.nix|nix|3=programs.envision = {
  enable = true;
  openFirewall = true; # This is set true by default
};}}
```
`<translate>`{=html}

## SteamVR

[SteamVR](https://store.steampowered.com/app/250820/SteamVR/) is a proprietary OpenVR runtime with compatibility for
OpenXR. It is part of [Steam](Steam "Steam"){.wikilink} and doesn\'t need any additional setup on NixOS apart from
enabling Steam.

After installing SteamVR through Steam and plugging in a SteamVR-compatible headset, SteamVR should work for the most
part.

On initial setup, SteamVR will ask for elevated permissions, to set up a file capability for one of its binaries. This
is needed to allow asynchronous reprojection to work. Clients need the `CAP_SYS_NICE` capability to acquire a
high-priority context, which is a requirement for asynchronous reprojection. `</translate>`{=html}

```{=mediawiki}
{{Note|<translate><!--T:24--> Steam is run in a bubblewrap-based FHS environment. This environment runs Steam in a user namespace, which prevents it from using any capabilities or setuid binaries. This means that asynchronous reprojection can not be used on NixOS, without patching the kernel to remove these restrictions completely, or modifying the bubblewrap binary used for running Steam to remove these capability protections. Both of these workarounds come with their own security tradeoffs. See this [https://github.com/NixOS/nixpkgs/issues/217119 Nixpkgs issue]</translate>}}
```
`<translate>`{=html}For wireless streaming from a [Steam Frame](Steam_Frame "Steam Frame"){.wikilink}, see [Steam
Frame](Steam_Frame "Steam Frame"){.wikilink}.

### Patching AMDGPU to allow high priority queues {#patching_amdgpu_to_allow_high_priority_queues}

By applying [this
patch](https://github.com/Frogging-Family/community-patches/blob/a6a468420c0df18d51342ac6864ecd3f99f7011e/linux61-tkg/cap_sys_nice_begone.mypatch),
the AMDGPU kernel driver will ignore process privileges and allow any application to create high priority contexts.
`</translate>`{=html}

```{=mediawiki}
{{Warning|<translate><!--T:27--> This removes intentional restrictions from the kernel, and it could cause scheduling issues. While it has not been reported that it does cause issues, this should be considered an unsupported configuration.</translate>}}
```
`<translate>`{=html}

#### Applying as a NixOS kernel patch {#applying_as_a_nixos_kernel_patch}

To workaround the `CAP_SYS_NICE` requirement, we can apply a kernel patch using the following NixOS configuration
snippet: `</translate>`{=html}

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=boot.kernelPatches = [
  {
    name = "amdgpu-ignore-ctx-privileges";
    patch = pkgs.fetchpatch {
      name = "cap_sys_nice_begone.patch";
      url = "https://github.com/Frogging-Family/community-patches/raw/master/linux61-tkg/cap_sys_nice_begone.mypatch";
      hash = "sha256-Y3a0+x2xvHsfLax/uwycdJf3xLxvVfkfDVqjkxNaYEo=";
    };
  }
];
}}
```
`<translate>`{=html} It is also possible to just patch amdgpu and build it as an out-of-tree module, as described in
[Linux_kernel#Patching_a_single_In-tree_kernel_module](Linux_kernel#Patching_a_single_In-tree_kernel_module "Linux_kernel#Patching_a_single_In-tree_kernel_module"){.wikilink}

### Patching bubblewrap to allow capabilities {#patching_bubblewrap_to_allow_capabilities}

By modifying the bubblewrap binary used for running Steam, you can allow processes in that FHS environment to acquire
capabilities. This removes the need for patching the kernel directly. This may become unnecessary if [bubblewrap
#653](https://github.com/containers/bubblewrap/issues/653) is merged and the flag is added to Steam\'s tooling.

**As of 2026-05, this may no longer be viable:** Steam now aggressively restores its own pressure vessel srt-bwrap on
startup, however deleting `~/.local/share/Steam/` has been
[reported](https://discourse.nixos.org/t/steam-fails-to-launch-with-patched-bwrap/75167) to help. `</translate>`{=html}

```{=mediawiki}
{{Warning|<translate><!--T:45--> This circumvents an intended security mechanism in bubblewrap, and allows all other software launched by steam, or running via steam-run to acquire these capabilities as well.</translate>}}
```
```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=programs.steam = let
  patchedBwrap = pkgs.bubblewrap.overrideAttrs (o: {
    patches = (o.patches or []) ++ [
      ./bwrap.patch
    ];
  });
in {
  enable = true;
  package = pkgs.steam.override {
    buildFHSEnv = (args: ((pkgs.buildFHSEnv.override {
      bubblewrap = patchedBwrap;
    }) (args // {
      extraBwrapArgs = (args.extraBwrapArgs or []) ++ [ "--cap-add ALL" ];
    })));
  };
};
}}
```
```{=mediawiki}
{{file|3=diff --git a/bubblewrap.c b/bubblewrap.c
index f8728c7..42cfe2e 100644
--- a/bubblewrap.c
+++ b/bubblewrap.c
@@ -876,13 +876,6 @@ acquire_privs (void)
       /* Keep only the required capabilities for setup */
       set_required_caps ();
     }
-  else if (real_uid != 0 && has_caps ())
-    {
-      /* We have some capabilities in the non-setuid case, which should not happen.
-         Probably caused by the binary being setcap instead of setuid which we
-         don't support anymore */
-      die ("Unexpected capabilities but not setuid, old file caps config?");
-    }
   else if (real_uid == 0)
     {
       /* If our uid is 0, default to inheriting all caps; the caller
|name=bwrap.patch|lang=diff}}
```
`<translate>`{=html} as an additional change, you may also need to replace Steam\'s own bwrap binary with a symbolic
link to this modified bwrap binary, found at
`~/.local/share/Steam/ubuntu12_32/steam-runtime/usr/libexec/steam-runtime-tools-0/srt-bwrap`.

Steam will periodically replace this modification with its own binary when steam-runtime updates, so you may need to
re-apply this change if it breaks.

### Setting SteamVR as default OpenXR runtime {#setting_steamvr_as_default_openxr_runtime}

To set SteamVR as the default OpenXR runtime, you have to add the following snippet to your Home Manager config:

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|3=xdg.configFile."openxr/1/active_runtime.json".text = ''
  {
     "file_format_version": "1.0.0",
      "runtime": {
      "VALVE_runtime_is_steamvr": true,
      "library_path": "${config.home.homeDirectory}/.local/share/Steam/steamapps/common/SteamVR/bin/linux64/vrclient.so",
      "name": "SteamVR"
      }
  }
  '';
}}
```
### *Letting SteamVR raise process priority with rtkit* {#letting_steamvr_raise_process_priority_with_rtkit}

SteamVR compositor and wireless link expose real-time thread priority with rtkit. You can enable it in your system
config:`{{file|/etc/nixos/configuration.nix|nix|3=security.rtkit.enable = true;
|name=/etc/nixos/configuration.nix|lang=nix}}`{=mediawiki}

## WayVR

[WayVR](https://github.com/wayvr-org/wayvr) is a lightweight OpenXR/OpenVR overlay for Wayland and X11 desktops. It
works with SteamVR as well as Monado/WiVRn natively. It was formerly named wlx-overlay-s.

#### SteamVR autostart {#steamvr_autostart}

When launching wlx-overlay-s in SteamVR (or any OpenVR compositor) it will register an autostart manifest. Currently,
this manifest will reference a Nix store path of wlx-overlay-s, which might get garbage collected after rebuilds of your
NixOS/Nix profile. A workaround is to regularly run the following command to update the manifest\'s store path:
`</translate>`{=html}

```{=mediawiki}
{{Commands|
# <translate><!--T:48--> Run WayVR and replace any running instance</translate>
$ wayvr --replace}}
```
`<translate>`{=html} You might also consider using a systemd user service to automatically do this when you log in to
your account: `</translate>`{=html} `{{file|/etc/nixos/configuration.nix|nix|
<nowiki>
systemd.user.services.wayvr = {
  description = "WayVR desktop overlay for OpenXR/OpenVR";
  partOf = [ "graphical-session.target" ];
  after = [ "graphical-session.target" ];
  wantedBy = [ "graphical-session.target" ];
  serviceConfig = {
    ExecStart = "${pkgs.wayvr}/bin/wayvr --replace";
    Restart = "on-failure";
  };
};
</nowiki>
}}`{=mediawiki} `<translate>`{=html}

## See also {#see_also}

- [Linux VR Adventures Wiki](https://vronlinux.org/)

`</translate>`{=html}

[Category:Video](Category:Video "Category:Video"){.wikilink}
[Category:Hardware](Category:Hardware "Category:Hardware"){.wikilink}
[Category:Desktop](Category:Desktop "Category:Desktop"){.wikilink}
[Category:Gaming](Category:Gaming "Category:Gaming"){.wikilink}
