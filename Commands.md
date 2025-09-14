# Commands

This page provides a detailed guide to all of the commands available in ResourcesTracker.

The main command is `/rstats`.

## View Player Statistics

This is the core command of the plugin. It generates a book containing a player's statistics.

### Usage

```
/rstats <player_name>
```

*   `<player_name>`: The name of the player whose statistics you want to view.

### Output

A book will be generated and placed in your inventory. This book contains a paginated list of all the blocks the player has broken and all the items they have picked up.

## Search for Specific Items

You can filter the statistics for a specific item by providing a search term.

### Usage

```
/rstats <player_name> [search_term]
```

*   `<player_name>`: The name of the player.
*   `[search_term]`: The item you want to search for (e.g., `diamond`, `netherite_ingot`). The search is **case-insensitive**.

### Example

```
/rstats Steve diamond
```

### Output

A book will be generated showing only the statistics for items containing "diamond" in their name. The book's title will also indicate the search term used.

## Control Notifications

This command allows admins to enable or disable the real-time notifications for themselves.

### Usage

```
/rstats notifications <enable|disable>
```

*   `enable`: You will start receiving notifications.
*   `disable`: You will stop receiving notifications.

### Output

A confirmation message will be sent to you in chat, confirming whether notifications have been enabled or disabled.
