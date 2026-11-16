This page attempts to cover everything related to the use of NVIDIA GPUs on NixOS.

## Enabling

### Kernel modules from NVIDIA {#kernel_modules_from_nvidia}

Kernel modules from NVIDIA offer better performance than other alternatives, but make the system unfree by requiring
proprietary userspace libraries that can interface with the kernel modules. Users that want to have a fully free and
open-source system should use [Nouveau](NVIDIA#Nouveau "Nouveau"){.wikilink} instead.

To enable them, add `"nvidia"` to the list of enabled video drivers defined by the `services.xserver.videoDrivers`
option.

```{=mediawiki}
{{Note|Since driver version 560, you also will need to decide whether to use the open-source or proprietary modules by setting the <code>hardware.nvidia.open</code> option to either <code>true</code> or <code>false</code> respectively.<br><br>Open-source kernel modules are preferred over and planned to steadily replace proprietary modules<ref>https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules/</ref>, although they only support GPUs of the Turing architecture or newer (from GeForce RTX 20 series and GeForce GTX 16 series onwards). Data center GPUs starting from Grace Hopper or Blackwell must use open-source modules — proprietary modules are no longer supported.<br><br>Make sure to allow [[Unfree software|unfree software]] even when using the open module as the user space part of the driver is still proprietary. Other unfree NVIDIA packages include <code>nvidia-x11</code>, <code>nvidia-settings</code>, and <code>nvidia-persistenced</code>.
}}
```
```{=mediawiki}
{{Warning|If you use a laptop with both dedicated and integrated GPUs, remember to [[#Hybrid_graphics_with_PRIME|configure PRIME]] in order to make your dedicated NVIDIA GPU work properly with your integrated GPU. Your configuration '''might not work''' if you skip this step.}}
```
```{=mediawiki}
{{file|configuration.nix|nix|<nowiki>
{
  hardware.graphics.enable = true;
  services.xserver.videoDrivers = [ "nvidia" ];
  hardware.nvidia.open = true;  # see the note above
}
</nowiki>}}
```
#### Beta/production branches {#betaproduction_branches}

By default, modules from the stable branch are used, which come from latest release available for the current
architecture --- while x86-64 and aarch64 systems follow the \"New Feature Branch\" releases as they remain actively
developed, 32-bit x86 and ARM systems remain on the 390.xx branch as that is the last branch with 32-bit support.

Instead of the stable branch, users can also switch to the beta branch, which has more new features and experimental
changes at the risk of containing more bugs, or the production branch, a more conservative, well-tested stable version
that is suitable for production use with minimum breakage, at the cost of being behind in terms of new features.

To use the beta or production branches, you need to set the `hardware.nvidia.branch` option to the appropriate
value:`{{file|||<nowiki>
{ ... }:
{ 
  # hardware.nvidia.branch = "stable; # Default
  hardware.nvidia.branch = "beta";
  hardware.nvidia.branch = "production";
}
</nowiki>|name=configuration.nix|lang=nix}}`{=mediawiki}All options can be found under the [NixOS options
search](Https://search.nixos.org/options?&query=hardware.nvidia.branch&type=options#show=option%253Ahardware.nvidia.branch).

#### Legacy branches {#legacy_branches}

GPUs of the Volta architecture or older (including Pascal, meaning GeForce 1000 cards and older) are no longer supported
by latest proprietary modules. Instead, users of these GPUs must use legacy branches that may still receive updates, as
long as the GPUs themselves remain supported by NVIDIA. You can find which legacy branch you need to use by searching
for your GPU model on [NVIDIA\'s official legacy driver support
list](https://www.nvidia.com/en-us/drivers/unix/legacy-gpu/).

To use the legacy branch, simply set:`{{file|3=<nowiki>
{ ... }:
{ 
  # Last version that supports Maxwell to Volta GPUs
  hardware.nvidia.branch = "legacy_580";
}
</nowiki>|name=configuration.nix|lang=nix}}`{=mediawiki}Nixpkgs does not endeavor to support all legacy branches since
older, unmaintained legacy branches can become incompatible with newer kernel and X server versions, and at some point
it becomes infeasible to patch them to cooperate with modern software. You can find the list of supported legacy
branches under [in the Nixpkgs
repository](https://github.com/NixOS/nixpkgs/blob/master/pkgs/os-specific/linux/nvidia-x11/default.nix).

### Nouveau

Nouveau is a set of free and open-source drivers for NVIDIA GPUs that provide 2D/3D acceleration for all NVIDIA GPUs.
Its use is in general not recommended due to its considerably worse performance compared to NVIDIA\'s kernel modules, as
it does not support reclocking (changing the GPU clock frequency on-demand) for many NVIDIA GPUs[^1]. Nevertheless it
remains a viable option for users who want a fully free and open-source operating system as it does not contain any
proprietary components, unlike NVIDIA\'s kernel modules and userspace libraries.

Nouveau is enabled by default whenever graphics are enabled, and does not need any extra
configuration.`{{file|configuration.nix|nix|<nowiki>
{
  hardware.graphics.enable = true;
}
</nowiki>}}`{=mediawiki}

## Configuring

### Power management {#power_management}

### Hybrid graphics with PRIME {#hybrid_graphics_with_prime}

Laptops often feature both an integrated GPU (iGPU) and a dedicated GPU (dGPU) in order to strike a balance between
performance and power consumption by allowing the dGPU to be used for performance-intensive tasks such as gaming, video
editing, 3D rendering, compute jobs, etc., leaving the iGPU to render common 2D elements like application windows and
the desktop environment.

PRIME is a technology developed to facilitate the cooperation between the two GPUs and is critical for the laptop\'s
graphical performance. Depending on your needs, you can configure PRIME in one of three modes, which have different
tradeoffs in terms of performance and battery life.

#### Common setup {#common_setup}

All PRIME configurations require setting the PCI bus IDs of the two GPUs. One easy way to do find their IDs is by
running `lspci` from the `pciutils` package, and then finding devices that are classified as VGA controllers. After
double checking that the listed devices are indeed your integrated and dedicated GPUs, you can then find the PCI IDs at
the beginning of each line. Exact results may vary, but an example output might look like:

``` console
$ nix shell nixpkgs#pciutils -c lspci -D -d ::03xx
0000:00:02.0 VGA compatible controller: Intel Corporation TigerLake-H GT1 [UHD Graphics] (rev 01)
0000:01:00.0 VGA compatible controller: NVIDIA Corporation GA106M [GeForce RTX 3060 Mobile / Max-Q] (rev a1)
```

Before putting them into your configuration, however, **they must first be reformatted** --- assuming the bus address is
`<domain>`{=html}`:``<bus>`{=html}`:``<device>`{=html}`.``<func>`{=html}, convert all numbers from hexadecimal to
decimal, then the formatted string is `PCI:``<bus>`{=html}`@``<domain>`{=html}`:``<device>`{=html}`:``<func>`{=html}.
They can be set under `intelBusId`, `nvidiaBusId`, or `amdgpuBusId` in `hardware.nvidia.prime`, depending on the
manufacturer of the GPU:`{{file|configuration.nix|nix|<nowiki>
{
  hardware.nvidia.prime = {
    intelBusId = "PCI:0@0:2:0";
    nvidiaBusId = "PCI:1@0:0:0";
    # amdgpuBusId = "PCI:5@0:0:0"; # If you have an AMD iGPU
  };
}
</nowiki>}}`{=mediawiki}

#### Offload mode {#offload_mode}

```{=mediawiki}
{{Note|Offload mode is available '''since NixOS 20.09 and NVIDIA driver version 435.21''', and requires an NVIDIA GPU of the Turing generation, or newer and a compatible CPU — either an Intel CPU from the Coffee Lake generation or newer, or an AMD Ryzen. Offload mode is '''incompatible''' with sync mode.}}
```
Offload mode puts your dGPU to sleep and lets the iGPU handle all tasks, except if you call the dGPU specifically by
\"offloading\" an application to it. For example, you can run your laptop normally and it will use the energy-efficient
iGPU all day, and then you can offload a game from Steam onto the dGPU to make the dGPU run that game only. For many,
this is the most desirable option.

To enable offload mode, set the `hardware.nvidia.prime.offload.enable` option to `true`:

```{=mediawiki}
{{file|configuration.nix|nix|<nowiki>
{
  # For offloading, `modesetting` is needed additionally,
  # otherwise the X-server will be running permanently on nvidia,
  # thus keeping the GPU always on (see `nvidia-smi`).
  services.xserver.videoDrivers = [
    "modesetting"  # example for Intel iGPU; use "amdgpu" here instead if your iGPU is AMD
    "nvidia"
  ];

  hardware.nvidia.prime = {
    offload.enable = true;
    
    intelBusId = "PCI:0@0:2:0";
    nvidiaBusId = "PCI:1@0:0:0";
    # amdgpuBusId = "PCI:5@0:0:0"; # If you have an AMD iGPU
  };
}
</nowiki>}}
```
When you want to run a program on the dGPU, you only need to set a few environment variables for the driver to recognize
that offload mode should be used. If `hardware.nvidia.prime.offload.enableOffloadCmd` is set to true, NixOS will
generate a wrapper script named `nvidia-offload` that sets the right variables for
you:`{{file|nvidia-offload|bash|<nowiki>
export __NV_PRIME_RENDER_OFFLOAD=1
export __NV_PRIME_RENDER_OFFLOAD_PROVIDER=NVIDIA-G0
export __GLX_VENDOR_LIBRARY_NAME=nvidia
export __VK_LAYER_NV_optimus=NVIDIA_only
exec "$@"
</nowiki>}}`{=mediawiki}If everything is configured correctly, then running a program like `glxgears` should use the
iGPU, while running `nvidia-offload glxgears` should only use the dGPU.

#### Sync mode {#sync_mode}

```{=mediawiki}
{{Note|Sync mode is available '''since NixOS 19.03 and NVIDIA driver version 390.67''', and is '''incompatible''' with both offload and reverse sync modes. Sync mode also requires using a desktop manager that respects the <code>services.xserver.displayManager.setupCommands</code> option, including LightDM, GDM and SDDM.}}
```
In sync mode, rendering is completely delegated to the dGPU, while the iGPU only displays the rendered framebuffers
copied from the dGPU. Sync mode offers better performance and greatly reduces screen tearing, at the expense of higher
power consumption since the dGPU will not go to sleep when not needed, as is the case in offload mode. Sync mode may
also solve some issues with connecting a display in clamshell mode directly to the GPU.

To enable sync mode, set the `hardware.nvidia.prime.sync.enable` option to `true`:

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|<nowiki>
{
  hardware.nvidia.prime = {
    sync.enable = true;
    
    intelBusId = "PCI:0@0:2:0";
    nvidiaBusId = "PCI:1@0:0:0";
    # amdgpuBusId = "PCI:5@0:0:0"; # If you have an AMD iGPU
  };
}
</nowiki>}}
```
#### Reverse sync mode {#reverse_sync_mode}

```{=mediawiki}
{{Note|Reverse sync mode is available '''since NixOS 23.05 and NVIDIA driver version 460.39''' and is still an experimental, buggy feature<ref>https://forums.developer.nvidia.com/t/the-all-new-outputsink-feature-aka-reverse-prime/129828/67</ref>. '''Your mileage may vary.''' Reverse sync mode is '''incompatible''' with sync mode and requires using a desktop manager that respects the <code>services.xserver.displayManager.setupCommands</code> option, including LightDM, GDM and SDDM.}}
```
The difference between regular sync mode and reverse sync mode is that the **dGPU** is configured as the primary output
device, allowing displaying to external displays wired to it and not the iGPU (more common).

To enable reverse sync mode, set the `hardware.nvidia.prime.reverseSync.enable` option to `true`:

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|<nowiki>
{
  hardware.nvidia.prime = {
    reverseSync.enable = true;

    intelBusId = "PCI:0@0:2:0";
    nvidiaBusId = "PCI:1@0:0:0";
    # amdgpuBusId = "PCI:5@0:0:0"; # If you have an AMD iGPU
  };
}
</nowiki>}}
```
### Wayland

#### Requirements

Wayland requires kernel mode setting (KMS) to be enabled (Highly Recommended):
`{{file|/etc/nixos/configuration.nix|nix|<nowiki>
{
  hardware.nvidia.modesetting.enable = true;
}
</nowiki>}}`{=mediawiki}

#### Supported Compositors {#supported_compositors}

- **GNOME (Wayland)**

Fully supported on recent drivers (≥ 535 recommended, ≥ 555 strongly recommended).

- **KDE Plasma (Wayland)**

Usable since Plasma 6 with recent NVIDIA drivers, though some issues may remain.

- **Hyprland**

Generally works with recent NVIDIA drivers, but support is not officially guaranteed. Regressions may occur after driver
or compositor updates.

#### PRIME and Wayland {#prime_and_wayland}

- PRIME **sync** and **reverse sync** modes are **X11-only** and do not work under Wayland.
- PRIME **offload** works under Wayland, but application offloading may behave differently depending on the compositor.

#### Explict Sync {#explict_sync}

Drivers ≥ 555 introduce explicit sync support, which greatly improves frame pacing and reduces flickering and stuttering
under Wayland. For the best Wayland experience, recent NVIDIA drivers are strongly recommended.

## Tips and tricks {#tips_and_tricks}

### Check nixos-hardware {#check_nixos_hardware}

The [nixos-hardware](https://github.com/NixOS/nixos-hardware) project attempts to provide configurations that address
specific hardware quirks for different devices. It is possible that someone already wrote a hardware configuration for
your device and that usually takes care of drivers. If so, follow the upstream documentation to enable the required
modules.

### Multiple boot configurations {#multiple_boot_configurations}

Imagine you have a laptop that you mostly use in clamshell mode (docked, connected to an external display and plugged
into a charger) but that you sometimes use on the go.

In clamshell mode, using PRIME Sync is likely to lead to better performance, external display support, etc., at the cost
of potentially (but not always) lower battery life. However, when using the laptop on the go, you may prefer to use
offload mode.

NixOS supports \"specialisations\", which allow you to automatically generate different boot profiles when rebuilding
your system. We can, for example, enable PRIME sync by default, but also create a \"on-the-go\" specialization that
disables PRIME sync and instead enables offload mode:

```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|<nowiki>
{
  specialisation.on-the-go.configuration = {
    system.nixos.tags = [ "on-the-go" ];
    hardware.nvidia.prime = {
      offload = {
        enable = lib.mkForce true;
        enableOffloadCmd = lib.mkForce true;
      };
      sync.enable = lib.mkForce false;    
    };
  };
}
</nowiki>}}
```
(You can also add other settings here totally unrelated to NVIDIA, such as power profiles, etc.)

After rebuilding and rebooting, you\'ll see in your boot menu under each Generation an \"on-the-go\" option, which will
let you boot into the on-to-go specialisation for that generation.

See also the [nixos-hardware](https://github.com/NixOS/nixos-hardware/blob/master/common/gpu/nvidia/prime.nix)
implementation of a similar idea.

### Using GPUs on non-NixOS {#using_gpus_on_non_nixos}

If you\'re using Nix-packaged software on a non-NixOS system, you\'ll need a workaround to get everything
up-and-running. The [nixGL project](https://github.com/guibou/nixGL) provides wrapper to use GL drivers on non-NixOS
systems. You need to have GPU drivers installed on your distro (for kernel modules). With nixGL installed, you\'ll run
`nixGL foobar` instead of `foobar`.

Note that nixGL is not specific to NVIDIA GPUs, and should work with just about any GPU.

### CUDA and using your GPU for compute {#cuda_and_using_your_gpu_for_compute}

See the [CUDA](CUDA "CUDA"){.wikilink} wiki page.

### Multi-Process Service (MPS) {#multi_process_service_mps}

[NVIDIA Multi-Process Service (MPS)](https://docs.nvidia.com/deploy/mps/index.html) allows multiple CUDA processes to
share a single GPU context. NixOS does not provide a dedicated module for MPS, so a custom systemd service is required:

```{=mediawiki}
{{file|configuration.nix|nix|<nowiki>
{ config, pkgs, ... }:
{
  systemd.services.nvidia-mps = {
    description = "NVIDIA CUDA Multi-Process Service";
    after = [ "nvidia-persistenced.service" ];
    requires = [ "nvidia-persistenced.service" ];
    wantedBy = [ "multi-user.target" ];
    path = [ config.hardware.nvidia.package.bin ];
    serviceConfig = {
      Type = "forking";
      ExecStart = "${config.hardware.nvidia.package.bin}/bin/nvidia-cuda-mps-control -d";
      ExecStop = "${pkgs.writeShellScript "nvidia-mps-stop" ''
        echo quit | ${config.hardware.nvidia.package.bin}/bin/nvidia-cuda-mps-control
      ''}";
      Restart = "on-failure";
      RestartSec = 5;
    };
  };
}
</nowiki>}}
```
```{=mediawiki}
{{Warning|The <code>path</code> option is required. The MPS control daemon uses <code>execlp</code> to spawn <code>nvidia-cuda-mps-server</code>, which must be in the service's <code>PATH</code>. Without it, the daemon appears to start normally but silently fails to spawn the server process. CUDA clients will receive Error 805 (<code>cudaErrorMpsConnectionFailed</code>).}}
```
To use MPS from [Docker](Docker "Docker"){.wikilink} containers, the MPS pipe directory must be mounted and the host IPC
namespace must be shared:

``` yaml
services:
  gpu-worker:
    ipc: host
    volumes:
      - /tmp/nvidia-mps:/tmp/nvidia-mps
    environment:
      CUDA_MPS_PIPE_DIRECTORY: /tmp/nvidia-mps
```

### Running Specific NVIDIA Driver Versions {#running_specific_nvidia_driver_versions}

```{=mediawiki}
{{Note|1=On a stable NixOS release, the default kernel may be too old for a newer driver, and the driver will then fail to build. In that case, switch to a newer kernel, for example <code>boot.kernelPackages = pkgs.linuxPackages_latest;</code> or a kernel from nixos-unstable. See '''[[FAQ/en#There's an updated version for $software on the unstable branch, but I use stable, how can I use it?|using packages from unstable]]''' and '''[[Linux kernel]]'''.}}
```
To pin a specific NVIDIA driver version, for example because the packaged driver fails to build against the newest
kernel , build it yourself with `mkDriver`:

```{=mediawiki}
{{file|3=<nowiki>
{ config, lib, ... }:
{
  hardware.nvidia.package = config.boot.kernelPackages.nvidiaPackages.mkDriver {
    version = "595.112.07";
    sha256_64bit = "sha256-Gjjs1Tii2mIypzMBhAY69Z6fyUbJCMylVb0HkJhIufA=";
    sha256_aarch64 = "sha256-7qQuOKX9xS/wpKa+bEOqsS2euJjJu182vl+6UU6bxR0=";
    openSha256 = "sha256-nQnXGCcvo4i7eGaVft3Xc9dRUPPH0v9Zi87cfI4i/Ys=";
    settingsSha256 = "sha256-2bWSou/9J3EojhSRXBol/+yGGu2XZ6EuCptb5qXHM14=";
    persistencedSha256 = "sha256-cGMEUXN7WPu822zZDLTSu6Owj8VXG4PNmhe9oKqMMKI=";
  };
}
</nowiki>|name=/etc/nixos/nvidia.nix|lang=nix}}
```
To get the hashes for another version, run this script with the version as its argument (e.g.
`./nvidia-hashes.sh 595.112.07`) and paste the output into your configuration:

``` bash
#!/usr/bin/env bash
set -euo pipefail
v=${1:?usage: $0 <driver-version>}

prefetch() {
  nix --extra-experimental-features nix-command store prefetch-file --json "$@" \
    | sed -n 's/.*"hash":"\([^"]*\)".*/"\1"/p' | grep . || echo "lib.fakeHash"
}

nv=https://download.nvidia.com/XFree86
gh=https://github.com/NVIDIA

cat <<EOF
hardware.nvidia.package = config.boot.kernelPackages.nvidiaPackages.mkDriver {
  version = "$v";
  sha256_64bit = $(prefetch "$nv/Linux-x86_64/$v/NVIDIA-Linux-x86_64-$v.run");
  sha256_aarch64 = $(prefetch "$nv/Linux-aarch64/$v/NVIDIA-Linux-aarch64-$v.run");
  openSha256 = $(prefetch --unpack "$gh/open-gpu-kernel-modules/archive/$v.tar.gz");
  settingsSha256 = $(prefetch --unpack "$gh/nvidia-settings/archive/$v.tar.gz");
  persistencedSha256 = $(prefetch --unpack "$gh/nvidia-persistenced/archive/$v.tar.gz");
};
EOF
```

Any file that doesn\'t exist for that version, such as a missing aarch64 build, gets `lib.fakeHash` instead of a hash.

The script only works for regular releases. Vulkan beta and data center drivers come from different URLs and need a
different set of hashes; for those, copy the approach used in
[nixpkgs](https://github.com/NixOS/nixpkgs/blob/master/pkgs/os-specific/linux/nvidia-x11/default.nix).

## Troubleshooting

### Booting to text mode {#booting_to_text_mode}

If you encounter the problem of booting to text mode you might try adding the NVIDIA kernel module manually with:

``` nix
boot.initrd.kernelModules = [ "nvidia" ];
boot.extraModulePackages = [ config.boot.kernelPackages.nvidia_x11 ];
```

### Screen tearing issues {#screen_tearing_issues}

First, try to switch to PRIME sync mode, as described above. If that doesn\'t work, try forcing a composition pipeline.

```{=mediawiki}
{{note|Forcing a full composition pipeline has been reported to reduce the performance of some OpenGL applications and may produce issues in WebGL. It also drastically increases the time the driver needs to clock down after load.}}
```
```{=mediawiki}
{{file|/etc/nixos/configuration.nix|nix|<nowiki>
hardware.nvidia.forceFullCompositionPipeline = true;
</nowiki>}}
```
### Flickering with Picom {#flickering_with_picom}

```{=mediawiki}
{{file|~/.config/picom/picom.conf|conf|<nowiki>
unredir-if-possible = false;
backend = "xrender"; # try "glx" if xrender doesn't help
vsync = true;
</nowiki>}}
```
### Graphical corruption and system crashes on suspend/resume {#graphical_corruption_and_system_crashes_on_suspendresume}

`powerManagement.enable = true` can sometimes fix this, but is itself unstable and is known to cause suspend issues.

`hardware.nvidia.powerManagement.enable = true` can also sometimes fix this issue; it is `false` by default.

```{=mediawiki}
{{Note|When the <code>hardware.nvidia.powerManagement.enable</code> option is enabled, the driver saves video memory to <code>/tmp</code> by default. If <code>/tmp</code> is backed by tmpfs (RAM) and the GPU VRAM usage exceeds the available space, the system will not resume and you will see a blank screen instead.

To resolve this, redirect the temporary file to a storage location with sufficient capacity (e.g., <code>/var/tmp</code>) using kernel parameters:
{{file|configuration.nix|nix|<nowiki>
boot.kernelParams = [ "nvidia.NVreg_TemporaryFilePath=/var/tmp" ];
</nowiki>}}
}}
```
If you have a modern NVIDIA GPU (Turing
[1](https://en.wikipedia.org/wiki/Turing_(microarchitecture)#Products_using_Turing) or later), you may also want to
investigate the `hardware.nvidia.powerManagement.finegrained` option:
[2](https://download.nvidia.com/XFree86/Linux-x86_64/460.73.01/README/dynamicpowermanagement.html)

[A potential fix](https://discourse.nixos.org/t/suspend-resume-cycling-on-system-resume/32322/12) that Interrupts the
gnome-shell in time so it's not trying to access the graphics hardware. [^2] The entire purpose is to manually \"pause\"
the GNOME Shell process just before the system sleeps and \"un-pause\" it just after the system wakes up.

<hr>

If you have graphical corruption upon waking from suspend, and the above causes the system to go back to sleep \~20-30
seconds after wakeup, the following may solve both issues:

```{=mediawiki}
{{File|3={
  # https://discourse.nixos.org/t/black-screen-after-suspend-hibernate-with-nvidia/54341/6
  # https://discourse.nixos.org/t/suspend-problem/54033/28
  systemd = {
    # Uncertain if this is still required or not.
    services.systemd-suspend.environment.SYSTEMD_SLEEP_FREEZE_USER_SESSIONS = "false";

    services."gnome-suspend" = {
      description = "suspend gnome shell";
      before = [
        "systemd-suspend.service"
        "systemd-hibernate.service"
        "nvidia-suspend.service"
        "nvidia-hibernate.service"
      ];
      wantedBy = [
        "systemd-suspend.service"
        "systemd-hibernate.service"
      ];
      serviceConfig = {
        Type = "oneshot";
        ExecStart = ''${pkgs.procps}/bin/pkill -f -STOP ${pkgs.gnome-shell}/bin/gnome-shell'';
      };
    };
    services."gnome-resume" = {
      description = "resume gnome shell";
      after = [
        "systemd-suspend.service"
        "systemd-hibernate.service"
        "nvidia-resume.service"
      ];
      wantedBy = [
        "systemd-suspend.service"
        "systemd-hibernate.service"
      ];
      serviceConfig = {
        Type = "oneshot";
        ExecStart = ''${pkgs.procps}/bin/pkill -f -CONT ${pkgs.gnome-shell}/bin/gnome-shell'';
      };
    };
  };

  # https://discourse.nixos.org/t/black-screen-after-suspend-hibernate-with-nvidia/54341/23
  hardware.nvidia.powerManagement.enable = true;
}|name=configuration.nix|lang=nix}}
```
### Black screen or \'nothing works\' on laptops {#black_screen_or_nothing_works_on_laptops}

The kernel module`i915`for Intel or`amdgpu`for AMD may interfere with the NVIDIA driver. This may result in a black
screen when switching to the virtual terminal, or when exiting the X session. A possible workaround is to disable the
integrated GPU by blacklisting the module, using the following configuration option (see also
[3](https://discourse.nixos.org/t/nvidia-gpu-and-i915-kernel-module/21307/3)):

``` nix
# intel
boot.kernelParams = [ "module_blacklist=i915" ];
# AMD
boot.kernelParams = [ "module_blacklist=amdgpu" ];
```

### NVIDIA Docker Containers {#nvidia_docker_containers}

See: [Docker#NVIDIA Docker Containers](Docker#NVIDIA_Docker_Containers "Docker#NVIDIA Docker Containers"){.wikilink}

## Disabling

### Kernel modules from NVIDIA {#kernel_modules_from_nvidia_1}

Normally, NVIDIA\'s kernel modules should be completely disabled by removing `"nvidia"` from
`services.xserver.videoDrivers`. If that fails to work, you can also manually blacklist the corresponding kernel
modules:

``` nix
{ 
  boot.blacklistedKernelModules = [
    "nvidia"
    "nvidiafb"
    "nvidia-drm"
    "nvidia-uvm"
    "nvidia-modeset"
  ];
}
```

### Nouveau {#nouveau_1}

Nouveau can be disabled by blacklisting the `nouveau` kernel module:

Note: This is done by default when using proprietary drivers

``` nix
{ 
  boot.blacklistedKernelModules = [ "nouveau" ];
}
```

Note that disabling both NVIDIA kernel modules and Nouveau effectively disables the GPU entirely.

## Footnotes

<references />

4\. <https://discourse.nixos.org/t/nvidia-open-breaks-hardware-acceleration/58770/1>

[Category:Video](Category:Video "Category:Video"){.wikilink}

[^1]: <https://www.phoronix.com/forums/forum/linux-graphics-x-org-drivers/open-source-nvidia-linux-nouveau/998310-nouveau-persevered-in-2017-for-open-source-nvidia-but-2018-could-be-much-better#post998316>

[^2]: <https://discourse.nixos.org/t/suspend-resume-cycling-on-system-resume/32322/12>
