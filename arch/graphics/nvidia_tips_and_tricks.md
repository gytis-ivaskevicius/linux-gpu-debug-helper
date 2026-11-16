[ja:NVIDIA/ヒントとテクニック](ja:NVIDIA/ヒントとテクニック "ja:NVIDIA/ヒントとテクニック"){.wikilink} [pt:NVIDIA
(Português)/Tips and tricks](pt:NVIDIA_(Português)/Tips_and_tricks "pt:NVIDIA (Português)/Tips and tricks"){.wikilink}
[ru:NVIDIA (Русский)/Tips and
tricks](ru:NVIDIA_(Русский)/Tips_and_tricks "ru:NVIDIA (Русский)/Tips and tricks"){.wikilink}
[zh-hans:NVIDIA/提示和技巧](zh-hans:NVIDIA/提示和技巧 "zh-hans:NVIDIA/提示和技巧"){.wikilink}

## Fixing terminal resolution {#fixing_terminal_resolution}

Since [NVIDIA#fbdev](NVIDIA#fbdev "NVIDIA#fbdev"){.wikilink} is enabled by default, the [Linux
console](Linux_console "Linux console"){.wikilink} should use the native monitor resolution without additional
configuration.

If you have disabled `{{ic|fbdev}}`{=mediawiki} or use an older version of the driver, the resolution may be lower than
expected. As a workaround, you can set the resolution in your [boot loader](boot_loader "boot loader"){.wikilink}
configuration.

For GRUB, see [GRUB/Tips and tricks#Setting the framebuffer
resolution](GRUB/Tips_and_tricks#Setting_the_framebuffer_resolution "GRUB/Tips and tricks#Setting the framebuffer resolution"){.wikilink}
for details. [1](https://forums.fedoraforum.org/showthread.php?t=306271)
[2](https://web.archive.org/web/20170405115954/https://www.reddit.com/r/archlinux/comments/4gwukx/nvidia_drivers_and_high_resolution_tty_possible/)

For [systemd-boot](systemd-boot "systemd-boot"){.wikilink}, set `{{ic|console-mode}}`{=mediawiki} in
`{{ic|''esp''/loader/loader.conf}}`{=mediawiki}. See [systemd-boot#Loader
configuration](systemd-boot#Loader_configuration "systemd-boot#Loader configuration"){.wikilink} for details.

For [rEFInd](rEFInd "rEFInd"){.wikilink}, set `{{ic|use_graphics_for +,linux}}`{=mediawiki} in
`{{ic|''esp''/EFI/refind/refind.conf}}`{=mediawiki}.[3](https://www.reddit.com/r/archlinux/comments/86lqc5/tty_resolution_nvidia_psaish/)
A small caveat is that this will hide the kernel parameters from being shown during boot.

```{=mediawiki}
{{Tip|If the above methods do not fix your terminal resolution, it may be necessary to disable Legacy BIOS mode entirely (often referred to as Compatibility Support Module, CSM, or Legacy Boot) in your UEFI settings. Before proceeding, make sure that all of your devices are configured to use UEFI boot.}}
```
## Using TV-out {#using_tv_out}

See [Wikibooks:NVIDIA/TV-OUT](Wikibooks:NVIDIA/TV-OUT "Wikibooks:NVIDIA/TV-OUT"){.wikilink}.

## X with a TV (DFP) as the only display {#x_with_a_tv_dfp_as_the_only_display}

The X server falls back to some \"default\" screen resolution (usually 640x480) if no monitor is automatically detected.
This can be a problem when using a DVI/HDMI/DisplayPort connected TV as the main display, and X is started while the TV
is turned off or otherwise disconnected.

To force NVIDIA to use the correct resolution, store a copy of the EDID somewhere in the file system so that X can parse
the file instead of reading EDID from the display.

To acquire the EDID, start `{{ic|nvidia-settings}}`{=mediawiki}. It will show some information in tree format, ignore
the rest of the settings for now and select the GPU (the corresponding entry should be titled *GPU-0* or similar), click
the *DFP* section (again, *DFP-0* or similar), click on the *Acquire EDID\...* button and store it somewhere, for
example, `{{ic|/etc/X11/dfp0.edid}}`{=mediawiki}.

If in the front-end mouse and keyboard are not attached, the EDID can be acquired using only the command line. Run an X
server with enough verbosity to print out the EDID block:

`$ startx -- -logverbose 6`

After the X server has finished initializing, close it and extract the EDID block from the [Xorg log
file](Xorg#General "Xorg log file"){.wikilink} using *nvidia-xconfig*:

`$ nvidia-xconfig --extract-edids-from-file ~/.local/share/xorg/Xorg.0.log --extract-edids-output-file ./dfp0.bin`

Edit the Xorg configuration by adding to the `{{ic|Device}}`{=mediawiki} section:

```{=mediawiki}
{{hc|/etc/X11/xorg.conf.d/20-nvidia.conf|
Option "ConnectedMonitor" "DFP"
Option "CustomEDID" "DFP-0:/etc/X11/dfp0.bin"
}}
```
The `{{ic|ConnectedMonitor}}`{=mediawiki} option forces the driver to recognize the DFP as if it were connected. The
`{{ic|CustomEDID}}`{=mediawiki} provides EDID data for the device, meaning that it will start up just as if the TV/DFP
was connected during the X process.

This way, one can automatically start a display manager at boot time and still have a working and properly configured X
screen by the time the TV gets powered on.

## Headless (no monitor) resolution {#headless_no_monitor_resolution}

In headless mode, resolution falls back to 640x480, which is used by VNC or Steam Link. To start in a higher resolution,
e.g. 1920x1080, edit `{{ic|xorg.conf}}`{=mediawiki} and specify a `{{ic|Virtual}}`{=mediawiki} entry in the
`{{ic|Display}}`{=mediawiki} subsection of section `{{ic|Screen}}`{=mediawiki}:

`Section "Screen"`\
`   [...]`\
`   SubSection     "Display"`\
`       Depth       24`\
`       Virtual     1920 1080`\
`   EndSubSection`\
`EndSection`

```{=mediawiki}
{{Tip|Using headless mode may be tricky and prone to error. For instance, in headless mode, desktop environments and {{Pkg|nvidia-utils}} do not provide a graphical way to change resolution. To facilitate setting up resolution one can use a DP or HDMI dummy adapter which simulates the presence of a monitor attached to that port. Then resolution change can be done normally using a remote session such as VNC or Steam Link.}}
```
## Check the power source {#check_the_power_source}

The NVIDIA X.org driver can also be used to detect the GPU\'s current source of power. To see the current power source,
check the \'GPUPowerSource\' read-only parameter (0 - AC, 1 - battery):

```{=mediawiki}
{{hc|$ nvidia-settings -q GPUPowerSource -t|1}}
```
## Listening to ACPI events {#listening_to_acpi_events}

NVIDIA drivers automatically try to connect to the [acpid](acpid "acpid"){.wikilink} daemon and listen to ACPI events
such as battery power, docking, some hotkeys, etc. If connection fails, X.org will output the following warning:

```{=mediawiki}
{{hc|~/.local/share/xorg/Xorg.0.log|
NVIDIA(0): ACPI: failed to connect to the ACPI event daemon; the daemon
NVIDIA(0):     may not be running or the "AcpidSocketPath" X
NVIDIA(0):     configuration option may not be set correctly.  When the
NVIDIA(0):     ACPI event daemon is available, the NVIDIA X driver will
NVIDIA(0):     try to use it to receive ACPI event notifications.  For
NVIDIA(0):     details, please see the "ConnectToAcpid" and
NVIDIA(0):     "AcpidSocketPath" X configuration options in Appendix B: X
NVIDIA(0):     Config Options in the README.
}}
```
While completely harmless, you may get rid of this message by disabling the `{{ic|ConnectToAcpid}}`{=mediawiki} option
in your `{{ic|/etc/X11/xorg.conf.d/20-nvidia.conf}}`{=mediawiki}:

`Section "Device"`\
`  ...`\
`  Driver "nvidia"`\
`  Option "ConnectToAcpid" "0"`\
`  ...`\
`EndSection`

If you are on laptop, it might be a good idea to install and enable the [acpid](acpid "acpid"){.wikilink} daemon
instead.

## Displaying GPU temperature in the shell {#displaying_gpu_temperature_in_the_shell}

There are three methods to query the GPU temperature. *nvidia-settings* requires that you are using X, *nvidia-smi* or
*nvclock* do not. Also note that *nvclock* currently does not work with newer NVIDIA cards such as GeForce 200 series
cards as well as embedded GPUs such as the Zotac IONITX\'s 8800GS.

### nvidia-settings {#nvidia_settings}

To display the GPU temperature in the shell, use *nvidia-settings* as follows:

```{=mediawiki}
{{hc|$ nvidia-settings -q gpucoretemp|
  Attribute 'GPUCoreTemp' (hostname:0[gpu:0]): 49.
    'GPUCoreTemp' is an integer attribute.
    'GPUCoreTemp' is a read-only attribute.
    'GPUCoreTemp' can use the following target types: GPU.
}}
```
In this case, the temperature of the GPU is 49°C.

In order to get just the temperature value, e.g. for use in utilities such as *rrdtool* or *conky*, execute:

```{=mediawiki}
{{hc|$ nvidia-settings -q gpucoretemp -t|49}}
```
### nvidia-smi {#nvidia_smi}

Use *nvidia-smi* which can read temps directly from the GPU without the need to use X at all, e.g. when running Wayland
or on a headless server.

To display the GPU temperature in the shell, use *nvidia-smi*:

```{=mediawiki}
{{hc|$ nvidia-smi|<nowiki>
Wed Feb 28 14:27:35 2024
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 550.54.14              Driver Version: 550.54.14      CUDA Version: 12.4     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce GTX 1660 Ti     Off |   00000000:01:00.0  On |                  N/A |
|  0%   49C    P8              9W /  120W |     138MiB /   6144MiB |      2%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI        PID   Type   Process name                              GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A    223179      G   weston                                        120MiB |
+-----------------------------------------------------------------------------------------+
</nowiki>}}
```
Only for temperature:

```{=mediawiki}
{{hc|$ nvidia-smi -q -d TEMPERATURE|2=
==============NVSMI LOG==============

Timestamp                                 : Wed Feb 28 14:27:35 2024
Driver Version                            : 550.54.14
CUDA Version                              : 12.4

Attached GPUs                             : 1
GPU 00000000:01:00.0
    Temperature
        GPU Current Temp                  : 49 C
        GPU T.Limit Temp                  : N/A
        GPU Shutdown Temp                 : 95 C
        GPU Slowdown Temp                 : 92 C
        GPU Max Operating Temp            : 90 C
        GPU Target Temperature            : 83 C
        Memory Current Temp               : N/A
        Memory Max Operating Temp         : N/A
}}
```
In order to get just the temperature for use in utilities such as *rrdtool* or *conky*:

```{=mediawiki}
{{hc|1=$ nvidia-smi --query-gpu=temperature.gpu --format=csv,noheader,nounits|2=49}}
```
### nvclock

[Install](Install "Install"){.wikilink} the `{{AUR|nvclock}}`{=mediawiki} package.

```{=mediawiki}
{{Note|''nvclock'' cannot access thermal sensors on newer NVIDIA cards such as Geforce 200 series cards.}}
```
There can be significant differences between the temperatures reported by *nvclock* and *nvidia-settings*/*nv-control*.
According to [this post](https://sourceforge.net/projects/nvclock/forums/forum/67426/topic/1906899) by the author
(thunderbird) of *nvclock*, the *nvclock* values should be more accurate.

## Overclocking and cooling {#overclocking_and_cooling}

```{=mediawiki}
{{Warning|Overclocking might permanently damage your hardware. You have been warned.}}
```
### Enabling overclocking in nvidia-settings {#enabling_overclocking_in_nvidia_settings}

```{=mediawiki}
{{Note|
* Some overclocking settings cannot be applied if the Xorg server is running in rootless mode. Consider [[Xorg#Xorg as Root|running Xorg as root]].
* You may also need to run ''nvidia-settings'' as root.
* Enabling DRM kernel mode setting may cause overclocking to become unavailable, regardless of the Coolbits value.
}}
```
Depending on the driver version, some overclocking features are enabled by default. Some unsupported overclocking
features need to be enabled via the *Coolbits* option in the `{{ic|Device}}`{=mediawiki} section:

`Option "Coolbits" "`*`value`*`"`

```{=mediawiki}
{{Tip|The ''Coolbits'' option can be easily controlled with the ''nvidia-xconfig'', which manipulates the Xorg configuration files: {{bc|1=# nvidia-xconfig --cool-bits=''value''}}}}
```
The *Coolbits* value is the sum of its component bits in the binary numeral system. The component bits are:

- ```{=mediawiki}
  {{ic|8}}
  ```
  (bit 3) - Enables additional overclocking settings on the *PowerMizer* page in *nvidia-settings*. Available since
  version 337.12 for the Fermi architecture and newer. [4](https://www.phoronix.com/scan.php?px=MTY1OTM&page=news_item)

- ```{=mediawiki}
  {{ic|16}}
  ```
  (bit 4) - Enables overvoltage using *nvidia-settings* CLI options. Available since version 346.16 for the Fermi
  architecture and newer. [5](https://www.phoronix.com/scan.php?page=news_item&px=MTg0MDI)

If you use an unsupported version of the driver, you may also need to use these bits:

- ```{=mediawiki}
  {{ic|1}}
  ```
  (bit 0) - Enables overclocking of older (pre-Fermi) cores on the *Clock Frequencies* page in *nvidia-settings*.
  Removed in version 343.13.

- ```{=mediawiki}
  {{ic|2}}
  ```
  (bit 1) - When this bit is set, the driver will \"attempt to initialize SLI when using GPUs with different amounts of
  video memory\". Removed in version 470.42.01.

- ```{=mediawiki}
  {{ic|4}}
  ```
  (bit 2) - Enables manual configuration of GPU fan speed on the *Thermal Monitor* page in *nvidia-settings*. Removed in
  version 470.42.01.

To enable multiple features, add the *Coolbits* values together. For example, to enable overclocking and overvoltage of
Fermi cores, set `{{ic|Option "Coolbits" "24"}}`{=mediawiki}.

The documentation of *Coolbits* can be found in `{{ic|/usr/share/doc/nvidia/html/xconfigoptions.html}}`{=mediawiki} and
[here](https://download.nvidia.com/XFree86/Linux-x86_64/575.64/README/xconfigoptions.html#Coolbits).

```{=mediawiki}
{{Note|An alternative is to edit and reflash the GPU BIOS either under DOS (preferred), or within a Win32 environment by way of [https://www.techpowerup.com/download/nvidia-nvflash/ nvflash] and [https://www.guru3d.com/files-details/nvidia-bios-editor-download-nibitor.html NiBiTor 6.0]. The advantage of BIOS flashing is that not only can voltage limits be raised, but stability is generally improved over software overclocking methods such as Coolbits. [https://ivanvojtko.blogspot.sk/2014/03/how-to-overclock-geforce-460gtx-fermi.html Fermi BIOS modification tutorial]}}
```
### Setting static 2D/3D clocks {#setting_static_2d3d_clocks}

Use [kernel module parameters](kernel_module_parameter "kernel module parameter"){.wikilink} to enable PowerMizer at its
maximum performance level (VSync will not work without this):

```{=mediawiki}
{{hc|/etc/modprobe.d/nvidia.conf|2=
options nvidia NVreg_RegistryDwords="PerfLevelSrc=0x2222"
}}
```
### Lowering GPU boost clocks {#lowering_gpu_boost_clocks}

With [Volta (NV140/GVXXX)](https://nouveau.freedesktop.org/CodeNames.html#NV140) GPUs and later, clock boost works in a
different way, and maximum clocks are set to the highest supported limit at boot. If that is what you want, then no
further configuration is necessary.

The drawback is the lower power efficiency. As the clocks go up, increased voltage is needed for stability, resulting in
a nonlinear increase in power consumption, heating, and fan noise. Lowering the boost clock limit will thus increase
efficiency.

Boost clock limits can be changed using *nvidia-smi*, running as root:

- List supported clock rates: `{{bc|$ nvidia-smi -q -d SUPPORTED_CLOCKS}}`{=mediawiki}
- Set GPU boost clock limit to 1695 MHz: `{{bc|# nvidia-smi --lock-gpu-clocks{{=}}`{=mediawiki}0,1695 \--mode{{=}}1}}
- Set Memory boost clock limit to 5001 MHz: `{{bc|# nvidia-smi --lock-memory-clocks{{=}}`{=mediawiki}0,5001}}

To optimize for efficiency, use *nvidia-smi* to check the GPU utilization while running your favorite game. VSync should
be on. Lowering the boost clock limit will increase GPU utilization, because a slower GPU will use more time to render
each frame. Best efficiency is achieved with the lowest clocks that do not cause the stutter that results when the
utilization hits 100%. Then, each frame can be rendered just quickly enough to keep up with the refresh rate.

As an example, using the above settings instead of default on an RTX 3090 Ti, while playing Hitman 3 at 4K@60, reduces
power consumption by 30%, temperature from 75 to 63 degrees, and fan speed from 73% to 57%.

### Saving overclocking settings {#saving_overclocking_settings}

Typically, clock and voltage offsets inserted in the *nvidia-settings* interface are not saved, being lost after a
reboot. Fortunately, there are tools that offer an interface for overclocking under the proprietary driver, able to save
the user\'s overclocking preferences and automatically applying them on boot. Some of them are:

- ```{=mediawiki}
  {{App|gwe|Graphical, applies settings on desktop session start.|https://gitlab.com/leinardi/gwe|{{AUR|gwe}}}}
  ```

- ```{=mediawiki}
  {{App|nvclock / systemd-nvclock-unit|Graphical, both apply settings on system boot.|http://www.linuxhardware.org/nvclock/|{{AUR|nvclock}} and {{AUR|systemd-nvclock-unit}}}}
  ```

- ```{=mediawiki}
  {{App|nvoc|Text based; profiles are configuration files in {{ic|/etc/nvoc.d/}}; applies settings on desktop session start.|https://github.com/yagoplx/nvoc|{{AUR|nvoc}}}}
  ```

Otherwise, `{{ic|GPUGraphicsClockOffset}}`{=mediawiki} and `{{ic|GPUMemoryTransferRateOffset}}`{=mediawiki} attributes
can be set in the command-line interface of *nvidia-settings* on [startup](Autostarting "startup"){.wikilink}. For
example:

`$ nvidia-settings -a "GPUGraphicsClockOffset[`*`performance_level`*`]=`*`offset`*`"`\
`$ nvidia-settings -a "GPUMemoryTransferRateOffset[`*`performance_level`*`]=`*`offset`*`"`

Where `{{ic|''performance_level''}}`{=mediawiki} is the number of the highest performance level. If there are multiple
GPUs on the machine, the GPU ID should be specified:

```{=mediawiki}
{{ic|1=[gpu:''gpu_id'']GPUGraphicsClockOffset[''performance_level'']=''offset''}}
```
### Custom TDP limit {#custom_tdp_limit}

```{=mediawiki}
{{Accuracy|It seems that not all cards support this. Among the 3 cards available to me: a desktop 3080 Ti, a mobile 1650 MaxQ, and a mobile 500 Ada, this only worked on the 3080 Ti; on the two laptops I got "not supported for GPU" warnings. Is this feature unavailable for mobile GPUs?}}
```
Modern NVIDIA graphics cards throttle frequency to stay in their TDP and temperature limits. To increase performance it
is possible to change the TDP limit, which will result in higher temperatures and higher power consumption.

For example, to set the power limit to 160.30W:

`# nvidia-smi -pl 160.30`

To set the power limit on boot (without driver persistence):

```{=mediawiki}
{{hc|/etc/systemd/system/nvidia-tdp.timer|2=
[Unit]
Description=Set NVIDIA power limit on boot

[Timer]
OnBootSec=5

[Install]
WantedBy=timers.target
}}
```
```{=mediawiki}
{{hc|/etc/systemd/system/nvidia-tdp.service|2=
[Unit]
Description=Set NVIDIA power limit

[Service]
Type=oneshot
ExecStart=/usr/bin/nvidia-smi -pl 160.30
}}
```
Now [enable](enable "enable"){.wikilink} the `{{ic|nvidia-tdp.timer}}`{=mediawiki}.

### Set fan speed at login {#set_fan_speed_at_login}

```{=mediawiki}
{{Accuracy|This will not work because manual configuration of GPU fan speed requires running ''nvidia-settings'' as root (even if Xorg itself is running as root).}}
```
You can adjust the fan speed on your graphics card with *nvidia-settings* console interface. First ensure that your Xorg
configuration has enabled the bit 2 in the [Coolbits](#Enabling_overclocking_in_nvidia-settings "Coolbits"){.wikilink}
option.

```{=mediawiki}
{{Note|GeForce 400/500 series cards cannot currently set fan speeds at login using this method. This method only allows for the setting of fan speeds within the current X session by way of ''nvidia-settings''.}}
```
Place the following line in your [xinitrc](xinitrc "xinitrc"){.wikilink} file to adjust the fan when you launch Xorg.
Replace `{{ic|''n''}}`{=mediawiki} with the fan speed percentage you want to set.

`nvidia-settings -a "[gpu:0]/GPUFanControlState=1" -a "[fan:0]/GPUTargetFanSpeed=`*`n`*`"`

You can also configure a second GPU by incrementing the GPU and fan number.

`nvidia-settings -a "[gpu:0]/GPUFanControlState=1" -a "[fan:0]/GPUTargetFanSpeed=`*`n`*`" \`\
`                -a "[gpu:1]/GPUFanControlState=1" -a "[fan:1]/GPUTargetFanSpeed=`*`n`*`" &`

If you use a login manager such as [GDM](GDM "GDM"){.wikilink} or [SDDM](SDDM "SDDM"){.wikilink}, you can create a
desktop entry file to process this setting. Create `{{ic|~/.config/autostart/nvidia-fan-speed.desktop}}`{=mediawiki} and
place this text inside it. Again, change `{{ic|''n''}}`{=mediawiki} to the speed percentage you want.

```{=mediawiki}
{{hc|~/.config/autostart/nvidia-fan-speed.desktop|2=
[Desktop Entry]
Type=Application
Exec=nvidia-settings -a "[gpu:0]/GPUFanControlState=1" -a "[fan:0]/GPUTargetFanSpeed=''n''"
X-GNOME-Autostart-enabled=true
Name=nvidia-fan-speed
}}
```
```{=mediawiki}
{{Note|Before driver version 349.16, {{ic|GPUCurrentFanSpeed}} was used instead of {{ic|GPUTargetFanSpeed}}.[https://devtalk.nvidia.com/default/topic/821563/linux/can-t-control-fan-speed-with-beta-driver-349-12/post/4526208/#4526208]}}
```
To make it possible to adjust the fanspeed of more than one graphics card, run:

`$ nvidia-xconfig --enable-all-gpus`\
`$ nvidia-xconfig --cool-bits=4`

```{=mediawiki}
{{Note|On some laptops (including the ThinkPad [https://devtalk.nvidia.com/default/topic/1052110/linux/can-t-control-gtx-1050-ti-max-q-fan-on-thinkpad-x1-extreme-laptop/post/5340658/#5340658 X1 Extreme] and [https://devtalk.nvidia.com/default/topic/1048624/linux/how-to-set-gpu-fan-speed/post/5321818/#5321818 P51/P52]), there are two fans, but neither are controlled by nvidia.}}
```
### Simple overclocking script using NVML {#simple_overclocking_script_using_nvml}

The Nvidia Management Library (NVML) provides an API that can manage the GPU\'s core and memory clock offsets and power
limit. To utilise this, you can install `{{Pkg|python-nvidia-ml-py}}`{=mediawiki} and then use the following Python
script with your desired settings. This script needs to be run as root after every restart to re-apply the overclock.

```{=mediawiki}
{{bc|1=
#!/usr/bin/env python

from pynvml import *

nvmlInit()

# This sets the GPU to adjust - if this gives you errors or you have multiple GPUs, set to 1 or try other values
myGPU = nvmlDeviceGetHandleByIndex(0)

# The GPU clock offset value should replace "000" in the line below.
nvmlDeviceSetGpcClkVfOffset(myGPU, 000)

# The memory clock offset should be **multiplied by 2** to replace the "000" below
# For example, an offset of 500 means inserting a value of 1000 in the next line
nvmlDeviceSetMemClkVfOffset(myGPU, 000)

# The power limit can be set below in mW - 216W becomes 216000, etc. Remove the below line if you don't want to adjust power limits.
nvmlDeviceSetPowerManagementLimit(myGPU, 000000)
}}
```
### Undervolting with NVML {#undervolting_with_nvml}

The NVML API also allows undervolting a GPU, which reduces power consumption and temperatures with minimal performance
loss or even a slight gain. This might be specially desirable for laptop users.

```{=mediawiki}
{{Note|Extreme undervolting can cause major instability issues, and specially if configured directly in the firmware, may render the computer unbootable. Because of this, some motherboards come with an undervolt protection setting, which must be disabled before proceeding (for example, this is the case with the Alienware m16 R1 laptop). Your mileage may vary depending on the motherboard's brand and model.

Moreover, undervolting, like overclocking, should be done in small incremental steps, while [[Stress testing|testing the system's stability]] in between.}}
```
[Install](Install "Install"){.wikilink} `{{Pkg|python-nvidia-ml-py}}`{=mediawiki}, [create](create "create"){.wikilink}
the following script and make it [executable](executable "executable"){.wikilink}:

```{=mediawiki}
{{hc|/usr/local/bin/nvidia-undervolt.py|2=
#!/usr/bin/env python

from ctypes import byref

import pynvml as nvml

# The GPU to adjust. With several GPUs, try other indices.
GPU_INDEX = 0

# Clock range in MHz. Supported clocks: nvidia-smi -q -d SUPPORTED_CLOCKS
LOCKED_CLOCKS_MHZ = ''(210, 2175)''

# Power limit in mW (216 W = 216000), must be within the allowed range (printed in stdout). 
# None keeps the driver's default.
POWER_LIMIT_mW = None

# Core clock offset in MHz per P-state: the voltage-frequency curve is lifted by this much,
# e.g. with +300 the voltage originally used at 1875 MHz is used at 1875 + 300 = 2175 MHz.
# {PState: Offset}
CORE_OFFSETS_MHZ = ''{0: 300, 3: 255}''

# Memory clock offset per P-state. Use twice the desired offset: 2000 runs 8000 MHz memory
# at 8000 + 2000 / 2 = 9000 MHz. Empty: no memory offsets.
# {PState: Offset}
MEMORY_OFFSETS_MHZ = {}


def set_offset(gpu, clock_type, pstate, mhz):
    offset = nvml.c_nvmlClockOffset_t()
    offset.version = nvml.nvmlClockOffset_v1
    offset.type = clock_type
    offset.pstate = getattr(nvml, f"NVML_PSTATE_{pstate}")
    offset.clockOffsetMHz = mhz
    nvml.nvmlDeviceSetClockOffsets(gpu, byref(offset))


def main():
    nvml.nvmlInit()
    try:
        gpu = nvml.nvmlDeviceGetHandleByIndex(GPU_INDEX)

        min_power, max_power = nvml.nvmlDeviceGetPowerManagementLimitConstraints(gpu)
        print(f"Allowed power limit: {min_power} mW to {max_power} mW")
        if POWER_LIMIT_mW is not None:
            nvml.nvmlDeviceSetPowerManagementLimit(gpu, POWER_LIMIT_mW)
            print(f"Power limit: {POWER_LIMIT_mW} mW")

        nvml.nvmlDeviceSetGpuLockedClocks(gpu, *LOCKED_CLOCKS_MHZ)
        print(f"Locked clocks: {LOCKED_CLOCKS_MHZ[0]} to {LOCKED_CLOCKS_MHZ[1]} MHz")

        for pstate, mhz in CORE_OFFSETS_MHZ.items():
            set_offset(gpu, nvml.NVML_CLOCK_GRAPHICS, pstate, mhz)
            print(f"P{pstate} core offset: +{mhz} MHz")
        for pstate, mhz in MEMORY_OFFSETS_MHZ.items():
            set_offset(gpu, nvml.NVML_CLOCK_MEM, pstate, mhz)
            print(f"P{pstate} memory offset: +{mhz} MHz")
    finally:
        nvml.nvmlShutdown()


if __name__ == "__main__":
    main()
}}
```
The details of the functions used can be read in the `{{ic|Device Commands}}`{=mediawiki} section of the [NVML API
documentation](https://docs.nvidia.com/deploy/nvml-api/index.html). [This Reddit
post](https://www.reddit.com/r/linux_gaming/comments/1fm17ea/comment/lo7mo09/) explains why the undervolting is done
this way, with a clock offset.

This script only applies the undervolt to the GPU\'s highest
[P-state](https://docs.nvidia.com/gameworks/content/gameworkslibrary/coresdk/nvapi/group__gpupstate.html). If you want
to configure other P-states aside from P0, check [this Reddit
post](https://www.reddit.com/r/linux_gaming/comments/1fm17ea/comment/n4vmb4k) for advice.

```{=mediawiki}
{{Note|Unfortunately, some GPUs do not support changing the power limit via the NVML API. This can be tested with {{ic|nvidia-smi -pl ''000''}} as root.

If this happens to you, remove or comment out the power limit section of the script, and as a last resource, you can [[#Dynamic_Boost|configure Dynamic Boost.]]}}
```
Run the script manually as root to apply the settings to your GPU and [test your
configuration](Stress_testing "test your configuration"){.wikilink}. **Do not apply your settings permanently unless you
have tested them and made sure no problems occur, i.e. your configuration is stable.**

After finding a good setup, you need to re-apply it at every boot. One way to do this is with a
[systemd](systemd "systemd"){.wikilink} service:

```{=mediawiki}
{{hc|/etc/systemd/system/nvidia-undervolt.service|2=
[Unit]
Description=NVIDIA GPU Undervolt Service
ConditionPathExists=/dev/nvidiactl
After=nvidia-persistenced.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/nvidia-undervolt.py
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=graphical.target
}}
```
Finally, [enable](enable "enable"){.wikilink} the service so your settings are applied every time the system boots up.

```{=mediawiki}
{{Note|Not enabling {{ic|nvidia-persistenced.service}} allows the GPU to be powered off without reapplying its state afterwards, meaning your undervolting settings would be reset when it powers up again.}}
```
## Kernel module parameters {#kernel_module_parameters}

```{=mediawiki}
{{Out of date|NVreg_UsePageAttributeTable has been removed from {{Pkg|nvidia-open}} in version 610.43.02 [https://github.com/NVIDIA/open-gpu-kernel-modules/commit/57130a2702d565be81200ea2e114abcb0455e8bb#diff-7a638a16889be4ff7f812061d5926985b54025f32a7f201d7197d0737eda08fcL260-L289]}}
```
Some options can be set as kernel module parameters, a full list can be obtained by running
`{{ic|modinfo nvidia}}`{=mediawiki} or looking at `{{ic|nv-reg.h}}`{=mediawiki}. See
[Gentoo:NVidia/nvidia-drivers#Kernel module
parameters](Gentoo:NVidia/nvidia-drivers#Kernel_module_parameters "Gentoo:NVidia/nvidia-drivers#Kernel module parameters"){.wikilink}
as well.

For example, enabling the following will enable the PAT feature [6](https://docs.kernel.org/arch/x86/pat.html), which
affects how memory is allocated. PAT was first introduced in Pentium III
[7](https://www.kernel.org/doc/ols/2008/ols2008v2-pages-135-144.pdf) and is supported by most newer CPUs (see
[wikipedia:Page attribute
table#Processors](wikipedia:Page_attribute_table#Processors "wikipedia:Page attribute table#Processors"){.wikilink}). If
your system can support this feature, it should improve performance.

```{=mediawiki}
{{hc|/etc/modprobe.d/nvidia.conf|2=
options nvidia NVreg_UsePageAttributeTable=1
}}
```
On some notebooks, to enable any NVIDIA settings tweaking you must include this option, otherwise it responds with
\"Setting applications clocks is not supported\" etc.

```{=mediawiki}
{{hc|/etc/modprobe.d/nvidia.conf|2=
options nvidia NVreg_RegistryDwords="OverrideMaxPerf=0x1"
}}
```
```{=mediawiki}
{{Note|As per [[Kernel module#Using modprobe.d]], you will need to [[regenerate the initramfs]] if using [[NVIDIA#DRM kernel mode setting|early KMS]].}}
```
## Preserve video memory after suspend {#preserve_video_memory_after_suspend}

By default the NVIDIA Linux drivers save and restore only essential video memory allocations on system suspend and
resume. Quoting NVIDIA:

:   The resulting loss of video memory contents is partially compensated for by the user-space NVIDIA drivers, and by
    some applications, but can lead to failures such as rendering corruption and application crashes upon exit from
    power management cycles.

Introduced as an \"experimental\" interface (originally named `{{ic|NVreg_PreserveVideoMemoryAllocations}}`{=mediawiki}
in the 430-590 series drivers), it enables saving all video memory (given enough space on disk or RAM). With 595+
drivers, it has been succeeded by the `{{ic|1=NVreg_UseKernelSuspendNotifiers=1
}}`{=mediawiki} [kernel module parameter](kernel_module_parameter "kernel module parameter"){.wikilink} which needs to
be set to save and restore all video memory contents.

Arch Linux enables these for supported drivers, making preserve work out of the box. NVIDIA has only enabled kernel
suspend notifiers by default from version 615.78.08 onwards.

To verify that `{{ic|NVreg_UseKernelSuspendNotifiers}}`{=mediawiki} is enabled, execute the following:

`# sort /proc/driver/nvidia/params`

Which should have a line `{{ic|UseKernelSuspendNotifiers: 1}}`{=mediawiki}, and also
`{{ic|TemporaryFilePath: "/var/tmp"}}`{=mediawiki}, which you can read about below. Drivers prior 595, should have a
line `{{ic|PreserveVideoMemoryAllocations: 1}}`{=mediawiki} for the same.

In the older 430-590 series drivers, the services `{{ic|nvidia-suspend.service}}`{=mediawiki},
`{{ic|nvidia-hibernate.service}}`{=mediawiki}, and `{{ic|nvidia-resume.service}}`{=mediawiki} are required and
[enabled](enabled "enabled"){.wikilink} by default, as per upstream requirements.

The aforementioned services are [disabled](disabled "disabled"){.wikilink} by default on 595+ drivers, as per upstream
requirements, as video memory preservation is now handled by kernel suspend notifiers, making the nvidia
suspend/hibernate services unnecessary.

See [NVIDIA\'s documentation](https://download.nvidia.com/XFree86/Linux-x86_64/575.64/README/powermanagement.html) for
more details.

```{=mediawiki}
{{Note|
* When using [[NVIDIA#DRM kernel mode setting|early KMS]], i.e. when the loading of {{ic|nvidia}} module happens in the initramfs, it has no access to {{ic|NVreg_TemporaryFilePath}} which stores the previous video memory: early KMS should not be used if hibernation is desired.
* As per [[Kernel module#Using modprobe.d]], you will need to [[regenerate the initramfs]] if using early KMS.
* The video memory contents are by upstream default saved to {{ic|/tmp}}, which is a [[tmpfs]]. [https://download.nvidia.com/XFree86/Linux-x86_64/575.64/README/powermanagement.html#PreserveAllVide719f0 NVIDIA recommends] using an other filesystem to achieve the best performance. This is also required if the size is not sufficient for the amount of memory. Arch Linux thus sets {{ic|1=nvidia.NVreg_TemporaryFilePath=/var/tmp}} by default on supported drivers.
* The chosen file system containing the file needs to support unnamed temporary files (e.g. ext4 or XFS) and have sufficient capacity for storing the video memory allocations (i.e. at least 5 percent more than the sum of the memory capacities of all NVIDIA GPUs). Use the command {{ic|1=nvidia-smi --query-gpu=memory.total --format=csv,noheader,nounits}} to list the memory capacities of all GPUs in the system.
* When using the 430-590 series drivers, the {{ic|nvidia-resume.service}} is marked as required by NVIDIA, but it can be optional, as its functionality is also provided by a {{man|8|systemd-sleep}} hook ({{ic|/usr/lib/systemd/system-sleep/nvidia}}) and it is invoked automatically. Note that [https://gitlab.gnome.org/GNOME/gdm/-/issues/784 GDM with Wayland] however explicitly requires {{ic|nvidia-resume.service}} to be [[enabled]].
}}
```
## S0ix power management {#s0ix_power_management}

When using
[suspend-to-idle](Power_management/Suspend_and_hibernate#Changing_suspend_method "suspend-to-idle"){.wikilink}
(`{{ic|s2idle}}`{=mediawiki}), the NVIDIA driver supports S0ix-based power management
[8](https://download.nvidia.com/XFree86/Linux-x86_64/575.64/README/powermanagement.html). It is disabled by default.

According to [NVIDIA\'s
documentation](https://download.nvidia.com/XFree86/Linux-x86_64/575.64/README/powermanagement.html):

:   S0ix-based suspend will consume more power than legacy S3 system suspend, but it will enter and exit suspend/resume
    more quickly.

To check whether the platform supports it, and whether it is enabled, execute the following:

```{=mediawiki}
{{hc|$ cat /proc/driver/nvidia/gpus/*/power|
...
S0ix Power Management:
 Platform Support:          Supported
 Status:                    Disabled
...
}}
```
If `{{ic|Platform Support}}`{=mediawiki} is `{{ic|Supported}}`{=mediawiki}, it can be enabled with the following [kernel
module parameter](kernel_module_parameter "kernel module parameter"){.wikilink}:

```{=mediawiki}
{{hc|/etc/modprobe.d/nvidia-s0ix.conf|2=
options nvidia NVreg_EnableS0ixPowerManagement=1
}}
```
After a reboot, `{{ic|Status}}`{=mediawiki} should read `{{ic|Enabled}}`{=mediawiki}.

```{=mediawiki}
{{Note|As per [[Kernel module#Using modprobe.d]], you will need to [[regenerate the initramfs]] if using [[NVIDIA#DRM kernel mode setting|early KMS]].}}
```
## Dynamic Boost {#dynamic_boost}

[Dynamic Boost](https://download.nvidia.com/XFree86/Linux-x86_64/575.64/README/dynamicboost.html) is a system-wide power
controller which manages GPU and CPU power, according to the workload on the system. It can particularly improve
performance in GPU-bound applications by raising the power limit accordingly.

The main requirement is laptops with Ampere (or newer) GPUs.

See [CPU frequency
scaling#nvidia-powerd](CPU_frequency_scaling#nvidia-powerd "CPU frequency scaling#nvidia-powerd"){.wikilink} for
detailed instructions.

```{=mediawiki}
{{Tip|Dynamic Boost would especially help those unable to manually set power limit. See [[NVIDIA Optimus#Low power usage (TDP)]].}}
```
## Driver persistence {#driver_persistence}

NVIDIA has a daemon that can be optionally run at boot. In a standard single-GPU X desktop environment the persistence
daemon is not needed and can actually create issues
[9](https://devtalk.nvidia.com/default/topic/1044421/linux/nvidia-persistenced-causing-60-second-reboot-delays). See the
[Driver Persistence](https://docs.nvidia.com/deploy/driver-persistence/index.html#persistence-daemon) section of the
NVIDIA documentation for more details.

To start the persistence daemon at boot, [enable](enable "enable"){.wikilink} the
`{{ic|nvidia-persistenced.service}}`{=mediawiki}. For manual usage see the [upstream
documentation](https://docs.nvidia.com/deploy/driver-persistence/index.html#usage).

## Forcing YCbCr with 4:2:0 subsampling {#forcing_ycbcr_with_420_subsampling}

If you are facing [limitations of older output
standards](Wikipedia:HDMI#Refresh_frequency_limits_for_standard_video "limitations of older output standards"){.wikilink}
that can still be mitigated by using YUV 4:2:0, the NVIDIA driver has an undocumented X11 option to enforce that:

`Option "ForceYUV420" "True"`

This will allow higher resolutions or refresh rates but will have detrimental impact on the image quality.

## Configure applications to render using GPU {#configure_applications_to_render_using_gpu}

See [PRIME#Configure applications to render using
GPU](PRIME#Configure_applications_to_render_using_GPU "PRIME#Configure applications to render using GPU"){.wikilink}.

[Category:Graphics](Category:Graphics "Category:Graphics"){.wikilink} [Category:X
server](Category:X_server "Category:X server"){.wikilink}
