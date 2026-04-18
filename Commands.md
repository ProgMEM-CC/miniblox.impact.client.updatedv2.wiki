# (Should be all) Commands

This should be exhaustive, and it includes some Impact-only commands.

## .bind <module> <key>

binds a module to a key

## .panic

Disables all modules (fixed)

## `.t <name>` / `.toggle <name>`

Toggles a module named `<name>`

## .modules

Lists all modules in all categories.

## .binds

Lists all binds, useful in case you are using someone else's binds and don't know what e.g. KillAura is bound to.

## .setoption

### `<module>`

Lists all settings for `<module>`

### `<module> <setting> <new value>`

Sets the setting named `<setting>` in `<module>` to `<new value>`

## .reset `<module>` `<setting>`

Resets the `<setting>` in `<module>` to its default value.

## `.config` / `.profile`

> [!TIP]
> Syntax, in all cases, will not start with prefix + command name (e.g. `.config <rest>` or `.profile <rest>`)
> because we don't want to repeat e.g. `.config` or `.profile` lol

### save <name>

Saves your current settings as a config / profile named `<name>`.

### load <name>

Loads a config named `<name>`.

### export

Exports your current config into the clipboard.

### import <config/config data/config json>

Imports a config and **OVERWRITES** your current one with the one you're importing.

> [!TIP]
> I suggest that you save your settings in another config before importing a config, and creating a new config for the current config.
> This can be done by running these commands:
> - `<.config / .profile> save main` (save your current settings to a config named `main`)
> - `<.config / .profile> save <name for this config>` (save your current settings as `<name for this config>`, which we will overwrite with the actual config data)
> - `<.config / .profile> import <config/config data/config json>` (imports the config and overwrites the data for this current config, which we backed up, so we're safe)
> Then, you will be able to use it, and then do (optionally you can save your edits for this config using `<.config / .profile> save <name for this config>`) `<.config / .profile> load main` when you want to switch back.

## .friend

> [!WARNING]
> Friends currently don't persist. Which means, if you close Miniblox and reopen it, the friend list will be empty.

### add `<username>`

Adds a player named `<username>` into your friends list.
All modules that can target them will no longer be allowed to do so,
until you remove them using `.friend remove <username>` (duh) or if you have the `NoFriends` module on.

## remove `<username>`

Removes a player named `<username>` into your friends list.
All modules that can target them will be allowed to do so,
until you add them back using `.friend add <username>`.

### list

Lists all friends you have added into the client.

## .report

> [!WARNING]
> This feature is **ONLY** implemented in Impact!

Opens a modal to report issues to this repository (the Impact client repository).

## .scriptmanager

> [!WARNING]
> This feature is **ONLY** implemented in Impact!

Toggles the ScriptManager if it's not enabled