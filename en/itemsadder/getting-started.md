# Getting started

[← Back to the index](README.md)

## What you need

- A **Paper** server with **ItemsAdder** and **Geyser-Spigot**.
- The two Shard files from the
  [Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases) page:
  - `shard-paper.jar`: the plugin;
  - `shard-geyser-extension.jar`: the Geyser extension.

Items and blocks work with the converted pack alone. **Furniture and thrown tridents** need the
plugin and the extension. `/shard export` needs only the plugin.

## Install Shard on the server

1. Stop the server.
2. Put `shard-paper.jar` in `plugins/`.
3. Put `shard-geyser-extension.jar` in `plugins/Geyser-Spigot/extensions/`.
4. Start the server. The plugin creates the `plugins/Shard/` folder.

Always replace both jars together, from the same version.

## What to send to the site

**Easiest way: a single zip.** With the Shard plugin on the server:

1. Run `/iazip` and wait for ItemsAdder to finish.
2. Run `/shard export` (from the console, or as a player with the `shard.export` permission, which
   OPs have by default).
3. Take `plugins/Shard/export/shard-export.zip` and send only that file to the site.

The zip holds only what is needed: the `generated.zip`, the ItemsAdder `contents/` folder (item
configs and resource packs) and `items_ids_cache.yml`. It does **not** include any plugin's
`config.yml`, player data or the rest of the `storage/` folder.

**Without the plugin**, add the files one by one (drag them in or use the buttons):

| What | Where it is on the server | Needed? |
|---|---|---|
| `generated.zip` | `plugins/ItemsAdder/output/` | Always. Run `/iazip` first so it is up to date |
| `contents/` folder | `plugins/ItemsAdder/contents/` | Recommended. Without it Shard does not know each item's material, or which items are furniture |
| `items_ids_cache.yml` (in the `storage/` folder) | `plugins/ItemsAdder/storage/` | Only if you have spears. See [spear.md](spear.md) |

Then click **Convert** and **Download result (.zip)**. The conversion runs in your browser, and no
file leaves your computer.

## Where each output file goes

Open the downloaded `.zip` and copy:

| Output file | Where it goes |
|---|---|
| `<pack name>.zip` | `plugins/Geyser-Spigot/packs/` |
| `custom_mappings/*.json` | `plugins/Geyser-Spigot/custom_mappings/` |
| `bundle.json` and `report.json` | `plugins/Geyser-Spigot/extensions/shard/` |
| `java_fix/` folder (only sometimes) | See [Java pack fix](#java-pack-fix-java_fix-folder) |

Then **restart the server**. A `/reload` does not reload Geyser properly.

## I changed something and Bedrock did not change

**Why:** Geyser reads the pack, the mappings and the extension only when the server starts. The
Bedrock client also keeps the old pack in its cache.

**How to fix:**
1. Run `/iazip` in ItemsAdder to build a new `generated.zip`.
2. Convert again on the site and replace **all** the files (pack, `custom_mappings/`,
   `bundle.json`, `report.json`).
3. **Restart the server.**
4. On Bedrock, leave and join again. If nothing changes, clear the client's pack cache
   (Settings → Storage → cached data).

## Java pack fix (`java_fix/` folder)

The output has a `java_fix/` folder only when ItemsAdder builds something wrong for **Java**
(spears and tridents with a model). Bedrock works without it, but Java players see the vanilla
item, upside down or purple.

**How to install:**
1. Copy what is in `java_fix/assets/` to
   `plugins/ItemsAdder/contents/shard_java_fix/resourcepack/assets/` (create the folders).
2. If `java_fix/` has more than `assets/` (for example `pack.mcmeta` and
   `shard_overlay_1_21_4_plus/`), copy those to `plugins/Shard/java_pack/`.
3. Only if you did step 2: in `plugins/ItemsAdder/config.yml`, add that folder to the list of
   packs ItemsAdder merges:

   ```yaml
   resource-pack:
     zip:
       merge_other_plugins_resourcepacks_folders:
       # keep what is already in the list and add:
       - Shard/java_pack
   ```

   Restart the server (or run `/iareload`) so ItemsAdder reads the new config.
4. Run **`/iazip`**. Java players need to leave, join again and accept the new pack.

Every time you convert again, delete the `shard_java_fix` and `Shard/java_pack` folders, copy the
new ones and run `/iazip`. **Do not skip copying them:** without them the next `/iazip` builds the
Java pack without the fix.

## Report warnings

The site shows the warnings in the **Warnings** tab, and the same content goes into `report.json`.
Each warning has a code. These ask you to do something:

| Code | What it means | What to do |
|---|---|---|
| `ITEM_MODEL_MISSING` | The item's model or texture is not in the pack | Check the model path in the IA config, run `/iazip` and convert again |
| `ITEM_BASE_UNKNOWN` | Shard does not know the item's Java material | Also send the `contents/` folder |
| `ITEM_STATE_SKIPPED` | A state (pulling, aiming, blocking…) points to a model that does not exist or is not 3D | Create the missing model or remove the state from the config |
| `JAVA_FIX_ITEM_DEFINITION` | The output has a Java fix for spears | Install the [`java_fix/`](#java-pack-fix-java_fix-folder) folder |
| `JAVA_FIX_TRIDENT_HAND` | The output has a Java fix for tridents | Install the [`java_fix/`](#java-pack-fix-java_fix-folder) folder |
| `JAVA_IA_LEGACY_CONFIG` | Trident or spear in the old `resource:` format, which IA builds wrong for Java | Change the config: see [trident.md](trident.md#on-java-the-trident-sits-low-sinks-into-the-ground-or-shows-a-purple-cube) or [spear.md](spear.md#on-java-the-spear-has-its-model-in-the-inventory-and-on-the-ground-but-is-vanilla-in-the-hand) |
| `PROJECTILE_CONVERTED` | The thrown trident will fly with the item's model | Install the Shard plugin and extension |
| `FURNITURE_SOLID_SERVER` | The furniture's collision comes from the server | See [furniture.md](furniture.md) |
| `FURNITURE_ITEM_MISSING` | The furniture has no converted model and is invisible on Bedrock | See [furniture.md](furniture.md#the-furniture-does-not-show-on-bedrock) |
| `SOUND_*` | A custom sound was not converted | See [sounds.md](sounds.md) |

These are only informational (nothing to do):

| Code | What it means |
|---|---|
| `ITEM_DISPLAY_CONTEXT_HAND` | The item looks different in the inventory or on the ground; only the hand look was converted |
| `ITEM_SPECIAL_FLIP_DROPPED` | Shard undid the "flip" IA copies from the vanilla trident, so the item is not upside down |
| `ITEM_BASE_RETARGETED` | Shard found the spear's real number in `items_ids_cache.yml` |
| `ITEM_DISPLAY_CONTEXT_VANILLA_HAND` | IA put the vanilla model in the hand; Shard used yours |
| `JAVA_FIX_SKIPPED` | ItemsAdder already builds the right file; there is no fix to install |

## Turn on the debug log

Create an empty file named `debug` (no extension) in `plugins/Shard/` and restart. The console then
shows `debug: ...` lines, for example `trident <id> carrier <id> -> projectile:...` when a trident
with a model is thrown. If that line does not show, the item was not recognized (see
[trident.md](trident.md#the-trident-is-invisible-when-thrown)). Delete the file to turn it off.

## `/shard export` failed

**`ItemsAdder generated.zip not found`**

- **Why:** ItemsAdder has not built the pack yet, or it is in another folder. The command looks in
  `plugins/ItemsAdder/output/generated.zip`.
- **How to fix:** run `/iazip`, wait for ItemsAdder's done message and run `/shard export` again.

**`Unknown command`**

- **Why:** the server's `shard-paper.jar` is old, or the server was not restarted after the jar was
  replaced.
- **How to fix:** update `shard-paper.jar` in `plugins/` and restart the server (do not use
  `/reload`).

**The site says the export version is newer than supported**

- **Why:** the plugin is newer than the site.
- **How to fix:** reload the site (Ctrl+F5) to get the new version. If it still happens, send the
  files one by one, as in the [What to send](#what-to-send-to-the-site) table.

## Updating Shard

When a new version is out, OPs get a chat notice with a download link (see [plugin.md](plugin.md)).

1. Download both new jars from the
   [Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases) page.
2. Stop the server and replace `plugins/shard-paper.jar` and
   `plugins/Geyser-Spigot/extensions/shard-geyser-extension.jar`.
3. If the release notes say so, convert again on the site and replace the output files.
4. Start the server. Your files in `plugins/Shard/` (languages, `config.yml`) stay.
