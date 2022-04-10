### Limits, Values and other
If you're not planning to change any config, it's recommended to put the difficulty on hard as the default config was configured based on that.

All values that require a number (not percentages though) can have any size you want, this is to allow players to customize it as much as java allows.
(I would not go this high since it may crash the app, but it's possible in some cases)

minimum allowed value: -2147483647 

maximum allowed value: 2147483647

if a player is given more affinity than the allowed min and max sizes, it will limit the Affinity of an user to the set limits.
(e.g.) User has 600 Affinity, server maximum limit is 1500.
If the user is given 1000 Affinity (1000 + 600 = 1600), he will have 1500 Affinity points since that's the limit of the server.

### points-per-minute
default: 3

How many points are given to all online players every minute

### block-mined
default: 2

How many points are given to players who've mined a block in the blocks section without a custom Affinity value

### player-hit
default: -1

How many Affinity points a player loses when hit

### affinity-per-heart-loss
default: -1

How many Affinity points a player loses based on how many hearts he has lost. (5 hearts = 5 * -1 = -5 Affinity points)

### pvp-kill
default: 20

How many points are gained when you kill a player

### pve-kill
default: 2

How many points are given to players who've killed a mob in the mobs section without a custom Affinity value

### death
default: -100

How many points are given when a player dies

### starting-affinity
default: 600

How many points a player gets when joining a server for the first time after the plugin is installed

### starting-min-affinity
default: -1

Minimum starting Affinity for players, this is different from the server limit as this is limited to players. This value is only given when the player joins the server for the first time after installing DynamicDifficulty

### starting-max-affinity
default: -1

maximum starting Affinity for players, this is different from the server limit as this is limited to players. This value is only given when the player joins the server for the first time after installing DynamicDifficulty

### min-affinity
default: 0

The server limit, no one can get a lower value than the one set here. (min & max affinity swap if you try to be funny)

### max-affinity
default: 1500

The server limit, no one can get a highervalue than the one set here. (min & max affinity swap if you try to be funny)

### mobs-count-as-pve:
default: list https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html

All mobs listed here will give Affinity points when killed, you can add custom values by typing `<mobtype>: <number>`, will use [pve-kill](https://github.com/JeannotM/DynamicDifficulty#pve-kill-1) if no custom value is given
- CREEPER: 3
- DROWNED

### blocks
default: list https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html

All blocks listed will give Affinity points when mined, you can add custom values by typing `<material>: <number>`, will use [block-mined](#block-mined) if no custom value is given
- ANCIENT_DEBRIS: 4
- DIAMOND_ORE

### toggle settings
#### silk-touch-allowed
default: false

Whether players can gain points by mining blocks when they have the silk touch enchant on their tool

#### prevent-affinity-loss-on-suicide
default: true

Whether players lose points if they do something that is considered as suicide.

#### no-changes-to-spawned-mobs
default: false

Whether Mobs spawned by spawn eggs and spawners are influenced by Dynamic Difficulty or not

#### randomize
default: false

Whether it will randomly choose values from each difficulty. (e.g.) you may do 3 hearts damage the first hit and the second hit may do 1.5 based on the difficulty chosen

#### advanced
Advanced features may need more configuring or may decrease performance
##### custom-mob-items-spawn-chance
default: false

You're able to change the armor mobs spawn with if this is enabled. You can configure that in the [custom-mob-items-spawn-chance](#custom-mob-items-spawn-chance) section

##### exact-percentage
default: true

if enabled, will calculate the exact value between 2 difficulties. E.g. easy (0 Affinity required) has 60% chance to hunger, normal has 80% (400 Affinity required). If the user has 200 Affinity and exact-percentage is enabled, the user has a 70% chance to hunger

### plugin-support
#### allow-papi
default: false

Whether to allowe papi implementation or not

#### use-prefix
default: true

Whether you want to use a custom prefix (allows custom color formatting) in each difficulty or just their standard name (doesn't allow custom color formatting)