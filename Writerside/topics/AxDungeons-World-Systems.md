# World Systems

* AxDungeons supports the builtin Bukkit world system that Spigot, Paper and its forks come with. We also support AdvancedSlimePaper, which is a Paper fork. If you plan on having a lot of active dungeons, AdvancedSlimePaper is highly recommended for the best performance.

> By default AxDungeons will use the Bukkit system. Go to the `hooks.yml` and find the `world-manager` section to modify this. You will have to restart the server after changing it. 

### Bukkit
- Uses the server's integrated world system.

**Pros**
- No setup required.

**Cons**
- Not intended for constant loading/unloading.
- Stores worlds on the disk, only keeps loaded chunks in ram.

### AdvancedSlimePaper

**Pros**
- Made for often loaded/unloaded worlds, like minigames, dungeons.
- Stores worlds in ram, all chunks are always loaded and fast.

**Cons**
- Requires using a [custom server jar](https://infernalsuite.com/download/asp).
- Doesn't work well with large worlds.