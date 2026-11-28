# Spear with a model

[← Back to the index](README.md)

Minecraft 26.x has spears (`WOODEN_SPEAR` … `NETHERITE_SPEAR`). In ItemsAdder an item with
`material: NETHERITE_SPEAR` (or another spear) uses that base. For the throwable trident, see
[trident.md](trident.md).

## The spear shows without my model (vanilla texture)

**Why:** ItemsAdder puts the spear's model in another item's list. The number the item really uses
is only in `plugins/ItemsAdder/storage/items_ids_cache.yml`, and without that file Shard does not
know which one it is.

**How to fix:**
1. On the site, also send the `plugins/ItemsAdder/storage/` folder (or just the
   `items_ids_cache.yml` file), together with the `generated.zip` and the `contents/` folder.
2. In the **Warnings** tab, the spear should show with `ITEM_BASE_RETARGETED`. Without that warning,
   the file was not sent or does not have the item: run `/iazip` and send the file again.
3. Replace the pack and the `custom_mappings/` and restart.

## On Java the spear stays vanilla

**Why:** it is the same problem as above, but in the Java pack. ItemsAdder does not build the file
that tells the Java client that this number uses your model. Warning `JAVA_FIX_ITEM_DEFINITION`.

**How to fix:**
1. Install the output's [`java_fix/`](getting-started.md#java-pack-fix-java_fix-folder) folder.
2. Run **`/iazip`**.
3. Join again on Java and accept the new pack.

If `JAVA_FIX_SKIPPED` shows, your ItemsAdder already builds that file and there is nothing to
install.

## On Java the spear has its model in the inventory and on the ground, but is vanilla in the hand

**Why:** the item uses the old ItemsAdder format (`resource:` with `generate: false` and
`model_path`). In that format IA uses your model only in the inventory, on the ground and in item
frames. In the hand it puts the vanilla spear. Warning `JAVA_IA_LEGACY_CONFIG`.

**How to fix:**
1. Change the item in the ItemsAdder config (`contents/<your pack>/configs/...yml`). Replace the
   `resource:` block with `material` and `graphics`, using your `model_path`:

   Before:
   ```yaml
   items:
     my_spear:
       resource:
         material: NETHERITE_SPEAR
         generate: false
         model_path: item/my_spear
   ```

   After:
   ```yaml
   items:
     my_spear:
       material: NETHERITE_SPEAR
       graphics:
         models:
           normal: item/my_spear
   ```

   Keep a copy of the original file.
2. Run **`/iazip`**, convert again on the site and replace the files (including `java_fix/`).
3. Restart the server, join on Java and accept the new pack.

## The spear has no animation on Bedrock

**Why:** the Bedrock spear poses (holding and attacking) need a tag Shard adds to the mapping of
every item with a `*_SPEAR` base.

**How to fix:** convert again on the site and replace the `custom_mappings/`. This case is not
confirmed in game yet; if the spear still does not move, send a screenshot and the `report.json`.
