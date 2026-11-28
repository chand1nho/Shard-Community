# Shard plugin: languages and update notice

[← Back to the index](README.md)

The `shard-paper.jar` plugin talks in chat in the game language of whoever gets the message:
English, Portuguese or Spanish. It also tells OPs when a new version is out on the
[Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases) page.

## Where the files are

| File | What it is for |
|---|---|
| `plugins/Shard/config.yml` | Default language and update notice settings |
| `plugins/Shard/language/en_US.yml` | English messages |
| `plugins/Shard/language/pt_BR.yml` | Portuguese messages |
| `plugins/Shard/language/es_ES.yml` | Spanish messages |

The files are created the first time the server starts with the plugin.

```yaml
# config.yml
default-language: en_US        # console and players with another language
update-checker:
  enabled: true                # false turns the notice off
  repository: SanCheipers/Shard-Wiki-Geyser-Conversor-
  interval-hours: 6
```

## How to edit or translate a message

1. Open the language file in `plugins/Shard/language/`.
2. Change the text between quotes. Colors and bold use the
   [MiniMessage](https://docs.advntr.dev/minimessage/format.html) format: `<green>`, `<bold>`, `<u>`...
3. **Keep the words between angle brackets that the plugin fills in**, such as `<file>`, `<size>`,
   `<current>`, `<latest>` and `<download>`.
4. Restart the server (do not use `/reload`).

To get the original texts back, delete the file and restart. The plugin creates it again.

## The new version notice does not show

- **Why:**
  - the installed version is already the newest;
  - the player is not OP and does not have the `shard.update.notify` permission;
  - `update-checker.enabled` is `false`, or `repository` was changed (the console says
    `update-checker.repository must be owner/name`);
  - the server has no internet access, or GitHub limited the requests (the console shows
    `update check got HTTP 403` or `update check failed`).
- **How to fix:** compare `/version Shard` with the latest release, check the player's permission
  and `config.yml`. The plugin tries again by itself every 6 hours.

## The messages are in English even though my game is in another language

- **Why:** the language comes from the player's game. Only Portuguese, Spanish and English have a
  file. Any other language, and the console, use `default-language` from `config.yml`, which is
  `en_US` out of the box. Right after joining, the game may not have sent its language to the server
  yet.
- **How to fix:** check the language in Options → Language. To change the default, set
  `default-language: pt_BR` (or `es_ES`) in `config.yml` and restart.

## A message shows the key name (e.g. `export.done`)

- **Why:** the key is neither in the language file nor in the jar. This happens with an old jar or a
  file with broken indentation.
- **How to fix:** update `shard-paper.jar`. If the console shows a YAML error at startup, delete the
  language file and restart to create it again.

## The message shows `<file>` or `<green>` written in chat

- **Why:** a tag in the edited file is not closed or has the wrong name.
- **How to fix:** compare with the original file (delete it and restart to see the default) and fix
  the tag.
