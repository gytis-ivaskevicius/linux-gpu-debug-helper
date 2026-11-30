[ja:バーチャルリアリティ](ja:バーチャルリアリティ "ja:バーチャルリアリティ"){.wikilink} [zh-hans:Virtual
reality](zh-hans:Virtual_reality "zh-hans:Virtual reality"){.wikilink}
`{{Expansion|Rewrite in progress: many things in this article are outdated|section=A rewrite or A complete Rewrite of the virtual reality page}}`{=mediawiki}

[Virtual reality](Wikipedia:Virtual_reality "Virtual reality"){.wikilink} is the process of simulating an environment
for a user, using a variety of peripherals, head mounted displays or
[CAVEs](Wikipedia:Cave_automatic_virtual_environment "CAVEs"){.wikilink}, and trackers. Instead of showing you a static
viewpoint from a screen, it renders your viewpoint relative to where you are standing, on a head-attached or projected
surface, to give an effect identical to your own eyes.

A number of peripherals have been released or are about to be released recently which have brought affordable, extremely
immersive virtual reality to everyone. Most of these peripherals have full or partial Linux support, and many have
[AUR](AUR "AUR"){.wikilink} packages.

## Hardware compatibility {#hardware_compatibility}

The following is a non-exhaustive list of currently supported VR/XR devices, and what software supports them.

### PCVR HMDs {#pcvr_hmds}

+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| Device            | SteamVR                                                                                                                                        | Monado                                                                                                                                          |
+===================+================================================================================================================================================+=================================================================================================================================================+
| Valve Index       | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| HTC Vive/Vive Pro | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| HTC Vive Pro Eye  | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | (eye tracking WIP)                                                                                                                             | (eye tracking WIP)                                                                                                                              |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| HTC Vive Pro 2    | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | ([custom driver and patches](https://github.com/CertainLach/VivePro2-Linux-Driver) needed)                                                     | (AMD GPUs only, 2 kernel patches required:                                                                                                      |
|                   |                                                                                                                                                | [1](https://github.com/CertainLach/VivePro2-Linux-Driver/blob/master/kernel-patches/0002-drm-edid-parse-DRM-VESA-dsc-bpp-target.patch)          |
|                   |                                                                                                                                                | [2](https://github.com/CertainLach/VivePro2-Linux-Driver/blob/master/kernel-patches/0003-drm-amd-use-fixed-dsc-bits-per-pixel-from-edid.patch)) |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| Bigscreen Beyond  | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | (AMD GPUs only, [kernel                                                                                                                        | (AMD GPUs only, [kernel                                                                                                                         |
|                   | patch](https://gist.github.com/galister/08cddf10ac18929647d5fb6308df3e4b/raw/0f6417b6cb069f19d6c28b730499c07de06ec413/combined-bsb-6-10.patch) | patch](https://gist.github.com/galister/08cddf10ac18929647d5fb6308df3e4b/raw/0f6417b6cb069f19d6c28b730499c07de06ec413/combined-bsb-6-10.patch)  |
|                   | required)                                                                                                                                      | required)                                                                                                                                       |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| Pimax HMDs        | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{No}}                                                                                                                                         | {{Y|WIP}}                                                                                                                                       |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | (planned)                                                                                                                                      | (might work with [kernel                                                                                                                        |
|                   |                                                                                                                                                | patch](https://gist.githubusercontent.com/TayouVR/60e3ee5f95375827a66a8898bea02bec/raw/c85135c8d8821ebb2fa85629d837a41de57e12ef/pimax.patch))   |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| WMR               | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | (common HMDs, Monado SteamVR plugin)                                                                                                           | (6DoF controllers experimental)                                                                                                                 |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| Oculus Rift CV1   | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | (RiftLinux recommended)                                                                                                                        | (RiftLinux recommended)                                                                                                                         |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| Oculus Rift S     | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Yes}}                                                                                                                                        | {{Yes}}                                                                                                                                         |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
|                   | (Monado SteamVR plugin)                                                                                                                        | (6DoF controllers experimental)                                                                                                                 |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
| Varjo HMDs        | ```{=mediawiki}                                                                                                                                | ```{=mediawiki}                                                                                                                                 |
|                   | {{Y|Yes*see notes}}                                                                                                                            | {{Y|Untested}}                                                                                                                                  |
|                   | ```                                                                                                                                            | ```                                                                                                                                             |
+-------------------+------------------------------------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+

Most Varjo HMDs will work out of the box. However on XR/VR series HMDs may not track correctly if you are not using the
lighthouse tracking mode. On XR series headsets, they will not have all cameras active. This is because a custom driver
is needed for these to work correctly This also includes LIDAR if your headset supports it. eye tracking WIP.

In addition, there is an experimental PC-PC stream client for WiVRn that might work with the above HMDs that are
supported by Monado.

### Standalone HMDs {#standalone_hmds}

Entries marked with \"Yes\" but without store links can be sideloaded from their corresponding project websites.

+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Device                | WiVRn                                                       | SteamVR through ALVR                                       | SteamVR through Steam Link                                                       |
+=======================+=============================================================+============================================================+==================================================================================+
| Meta Quest 2/3/3S/Pro | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{Yes}}                                                                          |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       | ([Meta Quest                                                | ([Meta Quest                                               | ([Meta Quest Store](https://www.oculus.com/experiences/quest/5841245619310585/)) |
|                       | Store](https://www.meta.com/experiences/7959676140827574/)) | Store](https://www.meta.com/experiences/7674846229245715)) |                                                                                  |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Meta Quest 1          | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{No}}                                                                           |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             | ([Sidequest](https://sidequestvr.com/app/9/alvr))          |                                                                                  |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Pico 4/4 Ultra        | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{Yes}}                                                                          |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             |                                                            | ([Pico                                                                           |
|                       |                                                             |                                                            | Store](https://store-global.picoxr.com/global/detail/1/7494362493653958711))     |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Pico Neo 3            | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{Yes}}                                                                          |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             |                                                            | ([Pico                                                                           |
|                       |                                                             |                                                            | Store](https://store-global.picoxr.com/global/detail/1/7494362493653958711))     |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| HTC Vive Focus 3      | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{Yes}}                                                                          |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             |                                                            | ([Viveport](https://www.viveport.com/apps/88fa627f-6c4e-4dc2-a3f2-f593d14c3207)) |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| HTC Vive XR Elite     | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{Yes}}                                                                          |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             |                                                            | ([Viveport](https://www.viveport.com/apps/88fa627f-6c4e-4dc2-a3f2-f593d14c3207)) |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Lynx R1               | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Yes}}                                                    | {{No}}                                                                           |
|                       | ```                                                         | ```                                                        | ```                                                                              |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Apple Vision Pro      | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{No}}                                                      | {{Yes}}                                                    | {{No}}                                                                           |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             | ([Apple App                                                |                                                                                  |
|                       |                                                             | Store](https://apps.apple.com/app/alvr/id6479728026))      |                                                                                  |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Samsung Galaxy XR     | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{No}}                                                     | {{No}}                                                                           |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       |                                                             | ([partially                                                |                                                                                  |
|                       |                                                             | working](https://github.com/alvr-org/ALVR/issues/3070))    |                                                                                  |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
| Steam Frame           | ```{=mediawiki}                                             | ```{=mediawiki}                                            | ```{=mediawiki}                                                                  |
|                       | {{Yes}}                                                     | {{Y|Untested}}                                             | {{Y|Yes, see [[#Steam Frame]]}}                                                  |
|                       | ```                                                         | ```                                                        | ```                                                                              |
|                       | ([GitHub                                                    |                                                            |                                                                                  |
|                       | issue](https://github.com/WiVRn/WiVRn/issues/1114))         |                                                            |                                                                                  |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+
|                       |                                                             |                                                            |                                                                                  |
+-----------------------+-------------------------------------------------------------+------------------------------------------------------------+----------------------------------------------------------------------------------+

#### Steam Frame {#steam_frame}

To enable Multi-Link streaming via the provided dongle, set your [regulatory
domain](regulatory_domain "regulatory domain"){.wikilink}.

After installing [SteamVR](#OpenVR_/_SteamVR "SteamVR"){.wikilink}, if you have issues with the default version, right
click on the application in Steam, select \"Manage\" and go to the \"Game Versions & Betas\" section. Select \"beta\".

### Tracking devices {#tracking_devices}

+-----------------------+-----------------------+-----------------------+-----------------+
| Device                | SteamVR               | Monado                | WiVRn           |
+=======================+=======================+=======================+=================+
| Vive/Tundra trackers  | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{Yes}}               | {{Yes}}               | {{Yes}}         |
|                       | ```                   | ```                   | ```             |
|                       | (native or spacecal)  | (native or motoc)     | (motoc)         |
+-----------------------+-----------------------+-----------------------+-----------------+
| SlimeVR trackers      | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{Yes}}               | {{Yes}}               | {{Yes}}         |
|                       | ```                   | ```                   | ```             |
+-----------------------+-----------------------+-----------------------+-----------------+
| Project Babble        | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{Yes}}               | {{Yes}}               | {{Yes}}         |
|                       | ```                   | ```                   | ```             |
|                       | (oscavmgr)            | (oscavmgr)            | (oscavmgr)      |
+-----------------------+-----------------------+-----------------------+-----------------+
| Eyetrack VR           | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{Yes}}               | {{Yes}}               | {{Yes}}         |
|                       | ```                   | ```                   | ```             |
|                       | (oscavmgr)            | (oscavmgr)            | (oscavmgr)      |
+-----------------------+-----------------------+-----------------------+-----------------+
| Mercury hand tracking | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{No}}                | {{Yes}}               | {{No}}          |
|                       | ```                   | ```                   | ```             |
|                       |                       | (survive driver only) |                 |
+-----------------------+-----------------------+-----------------------+-----------------+
| Lucid VR gloves       | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{C|?}}               | {{Yes}}               | {{No}}          |
|                       | ```                   | ```                   | ```             |
|                       |                       | (survive driver only) |                 |
+-----------------------+-----------------------+-----------------------+-----------------+
| Kinect based FBT      | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{Yes}}               | {{Yes}}               | {{Y|WIP}}       |
|                       | ```                   | ```                   | ```             |
|                       |                       | (experimental)        |                 |
+-----------------------+-----------------------+-----------------------+-----------------+
| Standable FBT         | ```{=mediawiki}       | ```{=mediawiki}       | ```{=mediawiki} |
|                       | {{Y|Setup-dependant}} | {{No}}                | {{No}}          |
|                       | ```                   | ```                   | ```             |
|                       | ^1^                   |                       |                 |
+-----------------------+-----------------------+-----------------------+-----------------+

1.  Depending on your SteamVR setup, may require modifications to SteamVR and/or Proton to allow the proper
    communication.

## Supported runtimes and toolkits {#supported_runtimes_and_toolkits}

### OpenXR

[OpenXR](https://www.khronos.org/openxr/) is an open, royalty-free standard for access to virtual reality and augmented
reality platforms and devices. It is maintained by the Khronos Group and adopted by most of the industry. Most runtimes
support OpenXR.

### Monado

[Monado](https://monado.dev/) is an open source OpenXR runtime developed by Collabora. It is under heavy development and
aims to provide a common runtime supporting most headsets. Current progress can be found here:
<https://monado.freedesktop.org/>

Install using `{{AUR|monado}}`{=mediawiki}.

#### Envision

[Envision](https://gitlab.com/gabmus/envision) is a graphical app that acts as an orchestrator to get a full
[Monado](https://lvra.gitlab.io/docs/fossvr/monado/) setup up and running with a few clicks. Envision attempts to
construct a working runtime with both a native OpenXR and an OpenVR API, provided by
[XRizer](https://github.com/Supreeeme/xrizer) or [OpenComposite](https://lvra.gitlab.io/docs/fossvr/opencomposite/), for
client applications to utilize.

#### WiVRn

[WiVRn](https://github.com/WiVRn/WiVRn/) is a runtime based on Monado, capable of streaming to standalone headsets. It
currently supports most available Android based HMDs, and also has experimental support for PC to PC streaming.

Upstream recommends to install `{{AUR|wivrn-server}}`{=mediawiki}, `{{AUR|xrizer}}`{=mediawiki} or
`{{AUR|xrizer-git}}`{=mediawiki} (for compatibility with Steam games and OpenVR applications), and optionally
`{{AUR|wivrn-dashboard}}`{=mediawiki} for the dashboard. It is also available [via
Flatpak](https://flathub.org/apps/io.github.wivrn.wivrn). You can install the Android client from your devices\' store,
download the prebuilt Android client from the [GitHub releases](https://github.com/WiVRn/WiVRn/releases) to sideload, or
compile it yourself according to the [build
documentation](https://github.com/WiVRn/WiVRn/blob/master/docs/building.md#client-headset).

### OpenVR / SteamVR {#openvr_steamvr}

OpenVR is an effort by Valve to create an open API for VR development. Unfortunately, while the API is open, the actual
default implementation (SteamVR) is not. SteamVR also provides an OpenXR runtime.

#### Setting up SteamVR {#setting_up_steamvr}

[Install](Install "Install"){.wikilink} [Vulkan](Vulkan "Vulkan"){.wikilink} and [Steam](Steam "Steam"){.wikilink}. If
using [NVIDIA](NVIDIA "NVIDIA"){.wikilink} drivers, you may need to set the
[VK_DRIVER_FILES](Vulkan#NVIDIA_-_vulkan_is_not_working_and_can_not_initialize "VK_DRIVER_FILES"){.wikilink} environment
variable. Required dependencies for 32-bit packages are: `{{AUR|lib32-gtk2}}`{=mediawiki},
`{{Pkg|lib32-libva}}`{=mediawiki}, `{{AUR|lib32-libvdpau}}`{=mediawiki}.

From Steam, install SteamVR from the tools menu.

#### ALVR

ALVR is a SteamVR driver which allows streaming to standalone headsets like the Meta/Oculus Quest. It is available [on
GitHub](https://github.com/alvr-org/ALVR).

#### Steam Link {#steam_link}

Valve\'s closed-source Steam Link App allows streaming games from a PC running SteamVR to supported headsets without
relying on third-party software. It supports both a VR mode for proper VR games and a flat-screen mode for desktop
games. If the App finds your PC but fails to connect to SteamVR, you may have to open some ports in your firewall as
described [here](https://help.steampowered.com/faqs/view/3E3D-BE6B-787D-A5D2).

### OpenHMD

[OpenHMD](http://www.openhmd.net/) is currently not maintained, and should be treated as deprecated for all but older
HMD\'s. It aimed to provide a Free and Open Source API and drivers for immersive technology, such as head mounted
displays with built in head tracking. The aim was to implement support for as many devices as possible in a portable,
cross-platform package.

OpenHMD only supports older devices such as Oculus Rift, HTC Vive, Sony PSVR, Deepoon E2 and others, so it is not needed
for newer devices, and should not be considered. Most of the HMD driver efforts are now going towards Monado. There\'s a
[fork](https://github.com/thaytan/OpenHMD) focusing on Oculus Rift CV1 tracking, and it\'s still recommended for that
specific headset; use Monado otherwise.

For the Oculus Rift CV1, [RiftLinux](#RiftLinux "RiftLinux"){.wikilink} is recommended instead of OpenHMD. It provides a
dedicated driver with full 6DoF headset and Oculus Touch controller tracking, multi-sensor Constellation tracking,
SteamVR support and a native OpenXR runtime.

#### SteamVR support {#steamvr_support}

It is possible to use OpenHMD with SteamVR. To do that, you need to install `{{AUR|steamvr-openhmd-git}}`{=mediawiki}
and create a symlink that points to the OpenHMD SteamVR driver inside your SteamVR drivers directory, for example:

`$ ln -s /usr/lib/steamvr/openhmd ~/.steam/steam/steamapps/common/SteamVR/drivers/openhmd`

### RiftLinux

[RiftLinux](https://github.com/AIIX/RiftLinux) is a complete, working open-source Linux driver and runtime specifically
designed for the Oculus Rift CV1. Based on a modified version of [Monado](https://monado.dev/), it provides fully
functional 6DoF headset and Oculus Touch controller tracking, Constellation sensor support, room-scale tracking, SteamVR
and native OpenXR support.

RiftLinux is the recommended solution for using the Oculus Rift CV1 on Linux. It provides prebuilt Arch Linux packages
and installation instructions in its [GitHub repository](https://github.com/AIIX/RiftLinux) and [user
documentation](https://aiix.github.io/RiftLinux/).

### PuppetXR

[PuppetXR](https://github.com/FlexW/puppetxr) is an open source OpenXR runtime that simulates a headset and two
controllers driven by keyboard and mouse, for developing and testing OpenXR applications without a headset. It shows the
application\'s view in a mirror window or runs headless, and can record and replay sessions for automated tests. It
supports Vulkan and OpenGL applications. It comes with a CLI that allows agents to controll easily input and observe
output.

Install using `{{AUR|puppetxr}}`{=mediawiki}, `{{AUR|puppetxr-bin}}`{=mediawiki} or `{{AUR|puppetxr-git}}`{=mediawiki}.
To use it for a single application, run the application with
`{{ic|1=XR_RUNTIME_JSON=/usr/share/openxr/1/puppetxr.json}}`{=mediawiki}. To make it the default runtime for your user,
symlink that file to `{{ic|~/.config/openxr/1/active_runtime.json}}`{=mediawiki}.

## Other software {#other_software}

### vr-video-player {#vr_video_player}

A simple tool to view any [X11](X11 "X11"){.wikilink} window inside your VR headset. vr-video-player supports
stereoscopic/180°/360° videos/games. vr-video-player also lets you view regular videos/games/windows inside VR as a flat
screen.

Available as `{{AUR|vr-video-player}}`{=mediawiki}.

#### xr-video-player {#xr_video_player}

A fork of vr-video-player for OpenXR and wayland that uses pipewire to capture a window or screen/s.

Available as `{{AUR|xr-video-player-git}}`{=mediawiki}.

#### Bino

A video player with a focus on 3D and Virtual Reality. Bino can play stereoscopic 3D and 360°/180° videos, and display
them on 3D displays and in Virtual Reality environments including SteamVR and CAVEs.

Available as `{{AUR|bino}}`{=mediawiki}, `{{AUR|bino-git}}`{=mediawiki} or
[Flatpak](https://flathub.org/en/apps/org.bino3d.bino).

### SideQuest

SideQuest can be used to install [APK files](Wikipedia:APK_file "APK file"){.wikilink} to your Oculus Quest. It is
available as `{{AUR|sidequest-bin}}`{=mediawiki}.

See <https://sidequestvr.com/setup-howto> for installation steps:

1.  Create an Oculus developer account.
2.  Turn on Quest in developer mode (e.g., with your phone) and connect your Quest via cable.
3.  Press *Allow USB debugging* inside Quest.

See the [SideQuest website](https://sidequestvr.com) for more information.

### WayVR

[WayVR](https://github.com/wlx-team/wayvr) is a lightweight OpenXR/OpenVR overlay that can mirror and control
X11/Wayland desktops. It can also act as a Wayland compositor.

Available as `{{AUR|wayvr}}`{=mediawiki} and `{{AUR|wayvr-git}}`{=mediawiki}.

### Stardust XR {#stardust_xr}

[Stardust XR](https://stardustxr.org/) ([GitHub](https://github.com/StardustXR)) is a modular XR display server. It can
act as an overlay (and can run side by side with wlx-overlay-s) or as a standalone application. It can provide a Wayland
compositor using `{{AUR|stardust-xr-flatland}}`{=mediawiki}, an application launcher with
`{{AUR|stardust-xr-protostar}}`{=mediawiki}, skyboxes/home environments with
`{{AUR|stardust-xr-atmosphere}}`{=mediawiki} and several other features using [other
packages](https://aur.archlinux.org/packages?K=stardust-xr). Install the server with
`{{AUR|stardust-xr-server}}`{=mediawiki}; you can also install `{{AUR|stardust-xr-telescope}}`{=mediawiki} for a premade
startup script.

### Standable

[Standable: Full Body Estimation](https://store.steampowered.com/app/2370570/Standable_Full_Body_Estimation/) is a paid
application specifically to help with full body tracking and estimation. In some areas, Standable can be quite useful
mostly in the terms of tracker calibration. Standable is well known for not being easy to work with on Linux. This is
because of how SteamVR handles loopback/virtual devices on Linux. Multiple things have to be modified for Standdable
work correctly. Namely the correct SteamVR directories have to be told to Standable & [Proton
](Steam#Proton_Steam_Play "Proton "){.wikilink}. It is also notable that **Standable only works on SteamVR** due to the
fact that it is a SteamVR plugin and requires [SteamDRM](https://partner.steamgames.com/doc/features/drm).

## Troubleshooting

### SteamVR support {#steamvr_support_1}

#### Configuration or startup errors {#configuration_or_startup_errors}

SteamVR/OpenVR creates a directory `{{ic|~/.openvr}}`{=mediawiki} that can get misconfigured over the various versions.
Delete that directory and completely uninstall/reinstall SteamVR.

It can also apparently have trouble accessing different HMD\'s under some configurations. Please refer to the HMD
compatibilty chart to see if your headset is compatible.

### Games/Programs

Most XR applications run without major issues through [Proton](Proton "Proton"){.wikilink} or Proton GE.
[Proton-GE-RTSP](https://github.com/SpookySkeletons/proton-ge-rtsp), which provides targeted fixes for VRChat and other
social VR platforms, can be installed using `{{AUR|protonup-qt}}`{=mediawiki} or `{{AUR|protonup-rs}}`{=mediawiki}. If a
game has issues running through Proton, please refer to the game\'s Linux/Wine compatibility information,
[ProtonDB](https://www.protondb.com/) and documentation for the XR runtimes and compatibility layers in use for possible
fixes.

### Other Issues {#other_issues}

Because of the nature of VR on Linux it is very common for a wide variety of issues to pop up, and because of the sheer
amount of possible issues, it is not possible to write out everything here. Instead, please refer to either the
software\'s respective documentation, the [Linux VR Adventures Wiki](https://lvra.gitlab.io), or the [Linux VR
Adventures Discord](https://discord.gg/phCEHFyMZP) for help on any possible issue you are facing.

[Category:Graphics](Category:Graphics "Category:Graphics"){.wikilink}
