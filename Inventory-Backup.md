# Inventory Backup

When a player dies, a backup of their inventory is made. The max amount of backups can be modified in the settings. These backups are stored according to index, starting at 0, i.e. index 0 is the most recent death backup, index 1 is the one before that, etc.

Several commands exists to help deal with inventory backups:
* The `check` command can be used to list the items in a specified player's backup.
* The `restore` command can be used to give the items in a specified player's backup to a target player.

See the [Commands](https://github.com/MaelstromPhx/BeyondTheGrave/wiki/Commands) page for more information about these commands.