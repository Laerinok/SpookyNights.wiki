# SpookyNights Mod Configuration Guide

This guide details all available options in the SpookyNights mod configuration files. There are two configuration files:

*   `spookynights-server.json`: Manages game mechanics such as creature spawning, loot, etc. These settings apply to all players on a server.
*   `spookynights-client.json`: Manages visual and personal options. These settings only apply to your own game.

**Important**: Before editing these files, it is recommended to make a backup copy. A syntax error in the JSON can prevent the mod from loading the configuration correctly.

---

## Server Configuration (`spookynights-server.json`)

### General Settings

`Version`
*   **Type**: `Text`
*   **Description**: Internal configuration version. **Do not modify this value.** It is used by the mod to manage configuration updates.
*   **Default**: `"1.0.0"`

`EnableCandyLoot`
*   **Type**: `true/false`
*   **Description**: If `true`, the mod's creatures will have a chance to drop candy upon death.
*   **Default**: `false`

`CandyLootTable`
*   **Type**: `List of objects`
*   **Description**: Defines the probability and quantity of candy dropped by each creature type. The format for each entry is `"creature_code": "chance@min-max"`.
    *   `chance`: A number between 0.0 and 1.0 (e.g., 0.4 for a 40% chance).
    *   `min-max`: The range of the quantity of candy dropped if the chance is successful.
    *   You can use `*` as a wildcard to target multiple variants of a creature.
*   **Example**: `"spookynights:spectraldrifter-corrupt": "0.4@2-3"` means the Corrupt Drifter has a 40% chance to drop between 2 and 3 candies.

### Spawning Conditions

`SpawnMultipliers`
*   **Type**: `List of objects`
*   **Description**: Allows you to adjust the spawn frequency of creature groups.
    *   `1.0` is the normal frequency.
    *   `< 1.0` reduces the frequency (e.g., `0.5` for half as often).
    *   `> 1.0` increases the frequency (e.g., `2.0` for twice as often).
*   **Example**: `"spookynights:spectralwolf-*": 0.5` will halve the spawn rate of all spectral wolf types.

`UseTimeBasedSpawning`
*   **Type**: `true/false`
*   **Description**: Enables or disables time-based conditions (day/night) for creature spawning. If set to `false`, creatures may spawn at any time.
*   **Default**: `true`

`SpawnOnlyAtNight`
*   **Type**: `true/false`
*   **Description**: If `true`, creatures will only spawn during the night.
*   **Default**: `true`

`NightTimeMode`
*   **Type**: `Text` ("Auto" or "Manual")
*   **Description**: Determines how the mod identifies "night".
    *   `"Auto"`: Night is determined by the ambient light level (see `LightLevelThreshold`).
    *   `"Manual"`: Night is determined by in-game hours (see `NightStartHour` and `NightEndHour`).
*   **Default**: `"Auto"`

`NightStartHour` / `NightEndHour`
*   **Type**: `Number`
*   **Description**: Only used if `NightTimeMode` is `"Manual"`. Defines the start and end hours of the night on a 24-hour cycle.
*   **Default**: `NightStartHour: 20.0`, `NightEndHour: 6.0`

`LightLevelThreshold`
*   **Type**: `Number`
*   **Description**: Only used if `NightTimeMode` is `"Auto"`. The maximum light level at which creatures can spawn. For reference, vanilla hostile creatures spawn at a light level of 7 or less.
*   **Default**: `7`

### Calendar and Lunar Conditions

`AllowedSpawnMonths`
*   **Type**: `List of numbers`
*   **Description**: Restricts creature spawning to specific months of the year. An empty list `[]` allows spawning in all months. (1 = January, 2 = February, etc.).
*   **Default**: `[]`

`SpawnOnlyOnLastDayOfMonth`
*   **Type**: `true/false`
*   **Description**: If `true`, creatures will only spawn on the last day of the in-game month.
*   **Default**: `false`

`SpawnOnlyOnLastDayOfWeek`
*   **Type**: `true/false`
*   **Description**: If `true`, creatures will only spawn on the last day of the in-game week.
*   **Default**: `false`

`SpawnOnlyOnFullMoon`
*   **Type**: `true/false`
*   **Description**: If `true`, creatures will only spawn during a full moon.
*   **Default**: `false`

`FullMoonSpawnMultiplier`
*   **Type**: `Number`
*   **Description**: A special spawn frequency multiplier that applies only during a full moon. It stacks with other multipliers.
*   **Default**: `2.0`

### Boss Configuration

`Bosses`
*   **Type**: `List of objects`
*   **Description**: Allows defining specific spawning rules for each boss type.
    *   `Enabled`: `true/false` - Enables or disables the spawning of this boss.
    *   `AllowedMoonPhases`: `List of text` - Restricts the boss's spawn to specific moon phases (e.g., `"full"`, `"new"`, `"waningcrescent"`). An empty list `[]` allows all phases.
*   **Example**: The giant spectral bear can only spawn during a full moon.

---

## Client Configuration (`spookynights-client.json`)

`Version`
*   **Type**: `Text`
*   **Description**: Internal configuration version. **Do not modify this value.**
*   **Default**: `"1.3.0"`

`EnableJackOLanternParticles`
*   **Type**: `true/false`
*   **Description**: If `true`, Jack O'Lanterns will emit particle effects (smoke, embers, etc.). Disabling this may improve performance.
*   **Default**: `true`