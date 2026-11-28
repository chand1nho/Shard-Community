# Throwable trident with a model

[← Back to the index](README.md)

In ItemsAdder, an item with `material: TRIDENT` becomes a throwable trident. Shard converts the
model in the hand, the model while flying and the pose while charging the throw. For melee spears
(`*_SPEAR`), see [spear.md](spear.md).

First, check that you sent the `generated.zip` **and** the `contents/` folder to the site
(see [getting-started.md](getting-started.md#what-to-send-to-the-site)).

## On Bedrock

### The model disappears and the vanilla trident shows

**Why:** the mappings file or the pack is not from the latest conversion, or the server was not
restarted.

**How to fix:** run `/iazip`, convert again on the site, replace the pack and the
`custom_mappings/` and restart the server.

### The trident is invisible when thrown

The trident hits and deals damage, but nothing is seen flying.

**Why:** ItemsAdder controls the thrown trident through packets, and Geyser does not even know it
exists. The Shard plugin and extension draw the flying model for Bedrock.

**How to fix:**
1. Install the **Shard plugin** (Paper) and the **Shard extension** (Geyser). Both are needed.
2. Put the output's `bundle.json` in `plugins/Geyser-Spigot/extensions/shard/`.
3. Check in the site's **Warnings** tab that the item has `PROJECTILE_CONVERTED`.
4. Restart the server.
5. If it still does not show, turn on the [debug log](getting-started.md#turn-on-the-debug-log) and
   throw it. You should see `trident ... carrier ... -> projectile:...`. Without that line, the
   installed `bundle.json` is from an old conversion: convert again and replace the files.

### The trident does not rise while charging the throw

**Why:** the charging pose is made during the conversion. If the item has an aiming model
(`<model>_throwing`) that is not in the pack, the `ITEM_STATE_SKIPPED` warning shows and Shard uses
the normal model raised.

**How to fix:** if you want your own aiming model, create the missing file (e.g.
`staff_2_throwing.json`) in ItemsAdder, run `/iazip` and convert again. Otherwise there is nothing
to do.

### It only rises in first person

Other players do not see it raised in third person.

**Why:** this is a Geyser 2.12 bug with custom tridents. The fix is in
[PR GeyserMC/Geyser#6759](https://github.com/GeyserMC/Geyser/pull/6759), which is not released yet.

**How to fix:** there is nothing to configure. When a Geyser version with the fix is out, update
Geyser and it will work without converting again.

## On Java

The problems below happen only for **Java** players: ItemsAdder builds wrong files for the custom
trident. Shard sends the fix in the output's `java_fix/` folder.

### On Java the trident sits low, sinks into the ground or shows a purple cube

In the hand it sits low on the screen, in third person it sinks into the ground and, while
charging, a purple cube shows. On Bedrock the same item is fine. Warning `JAVA_IA_LEGACY_CONFIG`.

**Why:** the item uses the old ItemsAdder format (`resource:` with `generate: false` and
`model_path`). In that format IA turns the model upside down and points the charging pose to a
model that does not exist (the purple cube).

**How to fix:**
1. Change the item in the ItemsAdder config (`contents/<your pack>/configs/...yml`). Replace the
   `resource:` block with `material` and `graphics`, using your `model_path` instead of
   `item/staff_2`:

   Before:
   ```yaml
   items:
     staff_2:
       display_name: Staff
       resource:
         material: TRIDENT
         generate: false
         model_path: item/staff_2
   ```

   After:
   ```yaml
   items:
     staff_2:
       display_name: Staff
       material: TRIDENT
       graphics:
         icon: shard_fix/item/staff_2_icon
         models:
           normal: shard_fix/item/staff_2
           throwing: shard_fix/item/staff_2_throwing
   ```

   Keep a copy of the original file. The `shard_fix/...` models come in Shard's `java_fix/`
   folder.
2. Run `/iazip`, send the new `generated.zip` and the `contents/` folder to the site and convert.
3. Install the output's [`java_fix/`](getting-started.md#java-pack-fix-java_fix-folder) folder,
   including the `Shard/java_pack` line in the ItemsAdder `config.yml`.
4. Restart the server and run **`/iazip`** again.
5. Join on Java, accept the new pack and test in first and third person.

If the item already used the `graphics` format and is backwards in the hand or purple/black in the
inventory, the `icon` points to a model. Use exactly the "After" format above.

### On Java the trident stays flat on the ground and in the inventory

**Why:** the trident's 3D icon is in the part of `java_fix/` outside `assets/`. ItemsAdder merges
that part only when the `Shard/java_pack` folder is in the `merge_other_plugins_resourcepacks_folders`
list of its `config.yml`.

**How to fix:**
1. Follow the [`java_fix/` install](getting-started.md#java-pack-fix-java_fix-folder), steps 2 and 3.
2. Restart the server (or `/iareload`) and run **`/iazip`**.
3. To check, open `plugins/ItemsAdder/output/generated.zip` and see that:
   - the `shard_overlay_1_21_4_plus/` folder exists;
   - the zip's `pack.mcmeta` has an entry with `"directory":"shard_overlay_1_21_4_plus"`.

If either is missing, ItemsAdder did not merge the folder. Check the path in the `config.yml` list
(it is relative to `plugins/`).

### On Java the thrown trident flies crooked, sticks in backwards or goes into the block

**Why:** the flying trident's pose comes from the hand model Shard builds in `java_fix/`. A
`java_fix/` folder from an old conversion has the old pose.

**How to fix:** convert again on the site, delete the `shard_java_fix` and `Shard/java_pack`
folders, copy the new ones, run **`/iazip`** and join again on Java. Throw the custom trident and a
vanilla one in the same direction: both should stick with the tip in the block and the rest
outside.

Shard finds the thin tip of the model by itself and puts it in front. If your model has its "tip" on
the thick end (an axe, for example), it may stick in backwards.
