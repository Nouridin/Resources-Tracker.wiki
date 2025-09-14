# Configuration

This page provides a detailed explanation of every option in the `config.yml` file.

The default configuration file is generated on the first run and can be found in `plugins/ResourcesTracker/config.yml`.

## Default Configuration

```yaml
# A list of materials that will trigger a notification when a player picks them up or breaks them.
# Use material names from https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
notify-on:
  - DIAMOND_ORE
  - ANCIENT_DEBRIS
  - NETHERITE_BLOCK

# Whether only OPs can use the /rstats command.
# If set to false, anyone can use the command.
Only-OP: true

# Whether to check for new updates on startup.
check-for-updates: true
```

## `notify-on`

This is a list of materials that will trigger a real-time notification for admins when a player either breaks the block or picks up the item.

*   **Type:** `List`
*   **Default:** `[DIAMOND_ORE, ANCIENT_DEBRIS, NETHERITE_BLOCK]`

You can find a full list of valid material names on the [Spigot Javadocs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

## `Only-OP`

This setting controls who can use the `/rstats` command.

*   **Type:** `Boolean`
*   **Default:** `true`

If set to `true`, only server operators (OPs) can use the command. If set to `false`, any player can use the command.

## `check-for-updates`

This setting controls whether the plugin will check for new versions on startup.

*   **Type:** `Boolean`
*   **Default:** `true`

If set to `true`, the plugin will contact the Modrinth API on startup to check for new updates. If a new version is found, a message will be logged to the console, and any OPs who join the server will be notified.
