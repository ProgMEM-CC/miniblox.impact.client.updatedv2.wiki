# I'm bored

lol,
not all commands are listed as usual.

## .bind <module> <key>

binds a module to a key

## .panic

Disables all modules (broken, because the [switch case](https://github.com/ProgMEM-CC/miniblox.impact.client.updatedv2/blob/e65e19bc8e9de7e7f83edd6498fa34b8d622eb48/vav4inject.js#L684) doesn't start with the command prefix / `.`, I'll fix it later).

# `.config` / `.profile`

> [!TIP]
> Syntax, in all cases, will not start with prefix + command name (e.g. `.config <rest>` or `.profile <rest>`)
> because we don't want to repeat e.g. `.config` or `.profile` lol

## save <name>

Saves your current settings as a config / profile named `<name>`.

## load <name>

Loads a config named `<name>`.

## import <config/config data/config json>

Imports a config and **OVERWRITES** your current one with the one you're importing.

> [!TIP]
> I suggest that you save your settings in another config before importing a config, and creating a new config for the current config.
> This can be done by running these commands:
> - `<.config / .profile> save main` (save your current settings to a config named `main`)
> - `<.config / .profile> save <name for this config>` (save your current settings as `<name for this config>`, which we will overwrite with the actual config data)
> - `<.config / .profile> import <config/config data/config json>` (imports the config and overwrites the data for this current config, which we backed up, so we're safe)
> Then, you will be able to use it, and then do (optionally you can save your edits for this config using `<.config / .profile> save <name for this config>`) `<.config / .profile> load main` when you're done.
