## Emulating and launchers {#emulating_and_launchers}

Games can be run by different applications. Some are able to include libraries from different platforms.

  Application                                                                                         Platform                                                                        Description                                                                                           nixpkgs
  --------------------------------------------------------------------------------------------------- ------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------
  [Steam](Steam "Steam"){.wikilink}                                                                   Steam                                                                           Stable support for Windows games. Linux games often incompatible due to interoperating differences.   `steam` `steam-run` `steam-runtime` `steam-original` `steam-unwrapped` `steam-small`
  [Lutris](Lutris "Lutris"){.wikilink}                                                                Epic Games, EA App, Flatpak, GOG, Humble Bundle, Steam, Ubisoft Connect, Wine                                                                                                         `lutris` `lutris-free` `lutris-unwrapped`
  [Legendary](https://github.com/legendary-gl/legendary) & [Rare](https://github.com/RareDevs/Rare)   Epic Games                                                                      Rare is a GUI for Legendary.                                                                          `legendary-gl` `rare`
  [Heroic](Heroic_Games_Launcher "Heroic"){.wikilink}                                                 Epic Games, GOG, Prime Gaming, Wine                                             Supports gamepad navigation. Uses Legendary unlike Lutris.                                            `heroic` `heroic-unwrapped`
  Itch.io                                                                                             Itch.io                                                                                                                                                                               `itch`
  PPSSPP                                                                                              PSP emulation                                                                                                                                                                         `ppsspp`
  [PCSX2](Playstation2 "PCSX2"){.wikilink}                                                            PS2 emulation                                                                                                                                                                         
  RPCS3                                                                                               PS3 emulation                                                                   Contains unfree blobs (PS3 firmware).                                                                 `rpcs3`
  [RetroArch](RetroArch "RetroArch"){.wikilink}                                                       Retro games emulation                                                                                                                                                                 
  [Wine](Wine "Wine"){.wikilink} & [Bottles](Bottles "Bottles"){.wikilink}                            Windows emulation and software management                                                                                                                                             `wineWow64Packages` `winetricks` `bottles`
  Dosbox                                                                                              DOS emulation                                                                                                                                                                         `dosbox`
  ScummVM                                                                                             runs hundreds of adventure and rpg games                                                                                                                                              `scummvm` or as a core in retroarch
                                                                                                                                                                                                                                                                                            

## List of games in Nixpkgs {#list_of_games_in_nixpkgs}

Below are some of the games available in Nixpkgs. To search for a specific game, please use [NixOS
Search](Searching_packages "NixOS Search"){.wikilink}.

  Name                                                                                                  Category                                                      Description                                                                                                                        nixpkgs
  ----------------------------------------------------------------------------------------------------- ------------------------------------------------------------- ---------------------------------------------------------------------------------------------------------------------------------- ----------------------------------------------------------------------------------------------------------
  [0 A.D.](https://play0ad.com/)                                                                        Strategy, Historical                                          Historical real-time strategy game.                                                                                                [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/0ad/default.nix)
  [Armagetron Advanced](https://www.armagetronad.org/)                                                  Arcade, Racing                                                A multiplayer Tron-like lightcycle racing game.                                                                                    [available](https://github.com/NixOS/nixpkgs/pull/263675)
  [Battle for Wesnoth](https://www.wesnoth.org/)                                                        Strategy, Turn-based                                          Turn-based strategy game with fantasy themes.                                                                                      [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/wesnoth/default.nix)
  [Cataclysm: Dark Days Ahead](https://cataclysmdda.org/)                                               Survival, Rogue-like                                          Post-apocalyptic survival game.                                                                                                    [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/cataclysm-dda/default.nix)
  [Chromium B.S.U.](https://chromium-bsu.sourceforge.io/)                                               Arcade, Space Shooter                                         Fast paced, arcade-style, top-scrolling space shooter.                                                                             available
  [Dungeon Crawl](https://crawl.develz.org/)                                                            Rogue-like, Adventure, Turn-based                             Open-source, single-player, role-playing roguelike game.                                                                           available
  [Dwarf Fortress](https://www.bay12games.com/dwarves/)                                                 Population Simulation, Management, Rogue-like, Sandbox, RPG   Decided what up to 200 dwarfs should do and build in a complex fantasy world.                                                      available
  [Endless Sky](https://endless-sky.github.io/)                                                         Space simulation, RPG                                         Explore a universe with different factions and ships.                                                                              [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/endless-sky/default.nix)
  [Exult (Ultima 7)](https://exult.sourceforge.io/)                                                     RPG                                                           Ultima 7, Ultima 7 Serpent Isle, Ultima 6 Remake                                                                                   available
  [FreeCiv](https://freeciv.org/)                                                                       Strategy, Turn-based                                          Civilization-building strategy game.                                                                                               [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/freeciv/default.nix)
  [FreeDink](https://www.gnu.org/software/freedink/)                                                    Adventure, RPG                                                Free, portable and enhanced version of the Dink Smallwood game engine.                                                             available
  [FreeDoom](https://freedoom.github.io/)                                                               FPS                                                           Free alternative to the Doom series.                                                                                               ***unavailable***
  [GZDoom](https://github.com/ZDoom/gzdoom)                                                             FPS                                                           A feature-centric port for all Doom engine games, based on ZDoom, adding an OpenGL renderer and powerful scripting capabilities.   [available](https://github.com/NixOS/nixpkgs/tree/nixos-24.05/pkgs/games/doom-ports/gzdoom)
  [LinCity](https://sourceforge.net/projects/lincity/)                                                  Simulation, Management                                        City simulation game.                                                                                                              available
  [LinCity-NG](https://github.com/lincity-ng/lincity-ng)                                                Simulation, Management                                        City simulation game.                                                                                                              available
  [Luanti](https://luanti.org)                                                                          Sandbox                                                       An open source voxel game engine.                                                                                                  available
  [Mindustry](https://mindustrygame.github.io/)                                                         Strategy, Sandbox                                             Sandbox tower defense game.                                                                                                        [available](https://github.com/NixOS/nixpkgs/tree/master/pkgs/games/mindustry)
  [NetHack](https://nethack.org/)                                                                       Rogue-like, RPG                                               Rogue-like game.                                                                                                                   available
  [OpenMW](https://openmw.org/)                                                                         RPG, Open world, Action-adventure                             Unofficial open source engine reimplementation of the game Morrowind.                                                              available
  [OpenRA](https://www.openra.net/)                                                                     Strategy, RTS                                                 Open-source implementation of Command & Conquer.                                                                                   [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/openra/default.nix)
  [OpenTTD](https://www.openttd.org/)                                                                   Simulation, Management                                        Business simulation game based on Transport Tycoon Deluxe.                                                                         [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/openttd/default.nix)
  [Shattered Pixel Dungeon](https://shatteredpixel.com/)                                                Rogue-like, RPG                                               Rogue-like dungeon crawler with pixel graphics.                                                                                    [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/shattered-pixel-dungeon/default.nix)
  [Simon Tatham\'s Portable Puzzle Collection](https://www.chiark.greenend.org.uk/~sgtatham/puzzles/)   Puzzle                                                        Simon Tatham\'s portable puzzle collection.                                                                                        available
  [Super Tux](https://www.supertux.org/)                                                                Platformer, Side-scroller                                     Classic 2D jump\'n run side-scroller game.                                                                                         available
  [SuperTuxKart](https://supertuxkart.net/de/Main_Page)                                                 Arcade, Racing                                                Kart racing game (like Super Mario Kart) featuring Tux and friends.                                                                [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/games/super-tux-kart/default.nix)
  [Tales of Maj\'Eyal (ToME 4)](https://te4.org/)                                                       Rogue-like, RPG, Turn-based                                   Rogue-like focused on exploration of procedurally generated dungeons.                                                              available
  [The Dark Mod](https://www.thedarkmod.com/main/)                                                      Stealth, FPS                                                  Stealth game inspired by the Thief series.                                                                                         [pending pull request](https://github.com/NixOS/nixpkgs/pull/356578)
  [The Powder Toy](https://powdertoy.co.uk/)                                                            Sandbox                                                       Classic \'falling sand\' physics sandbox game.Classic 2D jump\'n run sidescroller game.                                            available
  [Veloren](https://www.veloren.net/)                                                                   RPG, Sandbox                                                  Multiplayer voxel RPG set in a procedurally generated world.                                                                       [available](https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/ve/veloren/package.nix)
  [Xonotic](https://xonotic.org/)                                                                       FPS, Arena shooter                                            Fast-paced multiplayer shooter.                                                                                                    [available](https://github.com/NixOS/nixpkgs/tree/master/pkgs/games/xonotic)
                                                                                                                                                                                                                                                                                                         

## Installing games {#installing_games}

### Workarounds

Games that aren\'t yet available in nixpkgs can be played by other means, including but not limited to:

- `steam-run` as described in [Steam](Steam "Steam"){.wikilink} or by installing it then running `steam-run $GAME` or
  `steam-run ./$GAME`.
- `programs.nix-ld = { enable = true; libraries = pkgs.steam-run.fhsenv.args.multiPkgs pkgs; };` to run nearly any
  binary by including all of the libraries used by Steam.
  [(Source)](https://old.reddit.com/r/NixOS/comments/1d1nd9l/walking_through_why_precompiled_hello_world/)
- `appimage-run` as described in [Appimage](Appimage "Appimage"){.wikilink}.
- [Distrobox](Distrobox "Distrobox"){.wikilink} to virtualize an OS that has a package for your game.

### Renowned Explorers: International Society {#renowned_explorers_international_society}

Tested with version `renowned_explorers_international_society_522_26056.sh` from gog.com. It can be played with
`steam-run`, but it needs some libraries that are not normally included in Steam\'s FHS environment. One way to solve
this is to add an overlay:

``` nix
  nixpkgs.overlays = [
    (self: super: {
      steam-run = (super.steam.override {
        extraLibraries = pkgs: with pkgs;
          [
            libxkbcommon
            mesa
            wayland
            (sndio.overrideAttrs (old: {
              postFixup = old.postFixup + ''
                ln -s $out/lib/libsndio.so $out/lib/libsndio.so.6.1
              '';
            }))
          ];
      }).run;
    })
  ];
```

Adding `libxkbcommon`, `mesa`, and `wayland` is straightforward. The game expects the shared library `sdnio.so.6.1` to
exist, so we need to create a symbolic link after the installation of `sndio`.

## Possible performance optimisations {#possible_performance_optimisations}

While NixOS should provide perfectly reasonable performance, there does exist a number of ways to increase gaming
performance on existing hardware in the system. Do note however, that all of the below suggestions, only increase the
number of generated frames per second by a margin. To achieve much greater performance, better hardware is usually
needed.

### Disabling kernel split-lock mitigation {#disabling_kernel_split_lock_mitigation}

In kernel version 6.2, the sysctl `split_lock_mitigate` was added, in order to disable the punishment implemented in
kernel version 5.19 for abusing the kernel\'s split locks[^1]. This \"misery mode\" punishment is applied when the
`split_lock_detect` kernel parameter is set to its default \"warn\" mode[^2]. Disabling `split_lock_mitigate` should see
significant performance improvements in the games affected by the split lock\'s \"misery mode\"[^3][^4]. The
aforementioned sysctl and kernel parameter can each be configured in the system\'s `configuration.nix`.

``` nix
# Disable the "misery mode" delay penalty & synchronization
boot.kernel.sysctl."kernel.split_lock_mitigate" = 0; # accepts: 0|1

boot.kernelParams = [
  # And / Or disable split-lock detection entirely (also prevents the default "warn" log entries)
  "split_lock_detect=off" # accepts: off|warn|fatal|ratelimit:N (0 < N <= 1000)
];
```

The \"misery mode\" penalty was created to discourage the use of split-locks while still allowing misbehaving tasks to
run. Split-locks are undesirable because, among other reasons, they\'re slow and can be exploited as a Denial-of-Service
attacks[^5][^6]. Administrators of multi-user production systems may even prefer to set the detection mode to \"fatal\"
to ensure split-lock abuse doesn\'t occur. These concerns are often of less importance on personal gaming machines,
where the detection is often disabled for performance and compatibility reasons, sometimes by default[^7].

### Enabling GameMode {#enabling_gamemode}

Enabling [GameMode](GameMode "GameMode"){.wikilink} should also yield some performance improvement. How to install and
enable [GameMode](GameMode "GameMode"){.wikilink} is described its\' wiki page. Please note, that by default,
[GameMode](GameMode "GameMode"){.wikilink} disables split-lock mitigation[^8].

### Increase vm.max_map_count {#increase_vm.max_map_count}

If the value of the kernel parameter `vm.max_map_count` is too low, it can affect the stability and performance of some
games[^9]. As of writing the default value of `vm.max_map_count` in NixOS is `1048576`[^10]. According the the Arch
Linux Wiki, SteamOS uses a default value of `2147483642`[^11], equivalent to maximum value of a 32-bit signed integer
subtracted by 6. The value of `vm.max_map_count` can be altered in the system\'s `configuration.nix` file, as shown
below.

``` nix
boot.kernel.sysctl = {
  "vm.max_map_count" = 2147483642;
};
```

## Dedicated game server hosting {#dedicated_game_server_hosting}

[LinuxGSM](https://linuxgsm.com/) provides Docker images of dedicated game servers for a large amount of games. They can
be ran on NixOS as rootless podman containers.

Example for Counter-Strike 1.6 server:

``` nix
networking.firewall.allowedTCPPorts = [ 27015 ];
networking.firewall.allowedUDPPorts = [ 27015 ];

users.groups.linuxgsm = { };
users.users.linuxgsm = {
  group = "linuxgsm";
  isSystemUser = true;
  linger = true;
  # Podman stores everything in the user's home
  home = "/home/linuxgsm/";
  createHome = true;
  # needs to be enabled before Podman's first run as the user
  autoSubUidGidRange = true;
};

virtualisation.oci-containers.containers."cstrike" = {
  podman.user = "linuxgsm";
  user = "linuxgsm";
  extraOptions = [
    # Map linuxgsm UID to container linuxgsm UID
    "--userns=keep-id:uid=1000,gid=1000"
    "--user=0:0"
  ];
  image = "ghcr.io/gameservermanagers/gameserver:cs";
  ports = [
    "27015:27015/tcp"
    "27015:27015/udp"
  ];
  volumes = [
    "/home/linuxgsm/cstrike:/data"
  ];
};
```

## See also {#see_also}

- [Search in nixpkgs by \"game\"
  keyword](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=game)
- [Gaming on Nix (by fufexan)](https://github.com/fufexan/nix-gaming)
- [Linux Gaming Reddit wiki](https://www.reddit.com/r/linux_gaming/wiki/freegames/)
- [List of open-source video games
  (en.wikipedia)](wikipedia:List_of_open-source_video_games "List of open-source video games (en.wikipedia)"){.wikilink}
- [List of top rated open-source games](https://trilarion.github.io/opensourcegames/games/top.html)
- [List of open-source games (by bobeff)](https://github.com/bobeff/open-source-games)
- [List of libre games](https://libregamewiki.org/List_of_games)
- [LGames website](https://lgames.sourceforge.io/about.php)
- [Porting (en.wikipedia)](wikipedia:Porting "Porting (en.wikipedia)"){.wikilink}
- [Open-Source Game Clones website](https://osgameclones.com/)
- [NixOS Wiki GameMode page](GameMode "NixOS Wiki GameMode page"){.wikilink}
- [NixOS Wiki Chess page](Chess "NixOS Wiki Chess page"){.wikilink}

[Category:Gaming](Category:Gaming "Category:Gaming"){.wikilink}
[Category:Applications](Category:Applications "Category:Applications"){.wikilink}
[Category:Lists](Category:Lists "Category:Lists"){.wikilink}

[^1]: \"Linux Adding New Control Since Its Splitlock Detector Is Wrecking Some Steam Play Games\", Michael Larabel,
    2022-12-13, <https://www.phoronix.com/news/Linux-Splitlock-Hurts-Gaming> (Fetched 2026-09-12)

[^2]: \"Bus lock detection and handling\", Fenghua Yu and Tony Luck, 2021,
    <https://docs.kernel.org/arch/x86/buslock.html#software-handling> (Fetched 2026-10-22)

[^3]:

[^4]: \"Gaming\", Arch Linux Wiki, <https://wiki.archlinux.org/title/Gaming> (Fetched 2026-09-12)

[^5]: \"The search for the correct amount of split-lock misery\", Jonathan Corbet, 2022-10-19,
    <https://lwn.net/Articles/911219> (Fetched 2026-10-22)

[^6]: \"Performance impact of split locks\", Erik Rigtorp, 2020-01-16, <https://rigtorp.se/split-locks/> (Fetched
    2026-10-22)

[^7]: <https://github.com/CachyOS/linux-cachyos/issues/555>

[^8]: <https://github.com/FeralInteractive/gamemode/blob/a74b8106a2236d1f2696aa44c93bc4c8ef13b42e/example/gamemode.ini#L47>
    (Fetched 2026-09-12)

[^9]:

[^10]: <https://github.com/NixOS/nixpkgs/blob/dbf04e179e41d471e6abb307d393329a27dfdfe7/nixos/modules/config/sysctl.nix#L118>
    (Fetched, 2026-09-12)

[^11]:
