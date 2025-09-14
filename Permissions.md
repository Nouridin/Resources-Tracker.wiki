# Permissions

This page lists all of the permission nodes available in ResourcesTracker and explains what they do.

## `resourcestracker.notify`

*   **Description:** Grants a player the ability to receive real-time notifications when a player breaks or picks up a high-value item (as defined in the `notify-on` list in the `config.yml`).
*   **Default:** `OP`
*   **Recommended for:** Admins, Moderators, or any staff members who need to monitor player activity.

## Admin Commands

By default, the `/rstats` command is restricted to server operators (OPs). This is controlled by the `Only-OP` setting in the `config.yml` file.

If you want to grant access to the `/rstats` command to non-OP players, you will need to:

1.  Set `Only-OP: false` in your `config.yml`.
2.  Use a permissions plugin (like LuckPerms) to grant the `resourcestracker.command.rstats` permission to the desired players or groups. *(Note: This permission is not built-in and is only an example of what you would set up in your permissions plugin)*
