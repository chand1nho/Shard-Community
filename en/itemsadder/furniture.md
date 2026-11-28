# Furniture (ItemsAdder furniture)

[← Back to the index](README.md)

ItemsAdder furniture (`behaviours: furniture`) shows on Bedrock as entities with the 3D model. For
that you need:
- to send the `contents/` folder to the site (Shard reads from it which items are furniture);
- the **Shard plugin** and the **Shard extension** installed, with the output's `bundle.json` in
  `plugins/Geyser-Spigot/extensions/shard/`.

## The furniture does not show on Bedrock

**Why:** one of the pieces above is missing, or the furniture's model was not converted
(warning `FURNITURE_ITEM_MISSING` or `FURNITURE_NO_TEXTURE`).

**How to fix:**
1. Check that the Shard plugin and extension are installed and that `bundle.json` comes from the
   latest conversion.
2. In the site's **Warnings** tab, look for the furniture. With `FURNITURE_ITEM_MISSING`, the model
   is not in `generated.zip`: check the model path in the config and run `/iazip`.
3. Convert again, replace the files and restart.

## Why does my furniture have no collision?

You can walk through the table or the chair, on Bedrock and usually on Java too.

**Why:** the **server** makes the collision, not the pack. ItemsAdder places barrier blocks around
the furniture only when the config has `solid: true`. A `hitbox` alone is for clicking and breaking,
and has **no** collision. Warning `FURNITURE_SOLID_SERVER`.

**How to fix:** turn on `solid` in the ItemsAdder config:

```yaml
items:
  my_table:
    behaviours:
      furniture:
        entity: item_display
        solid: true          # places barriers: the furniture now has collision
        hitbox:              # area to click/break
          length: 1
          width: 1
          height: 1
```

Then run `/iazip`, convert again and restart. Geyser translates the barriers for Bedrock by itself.
Check the `hitbox` key names in the ItemsAdder docs for your version.

## I cannot break or use it on Bedrock

**Why:** breaking and clicking come from the ItemsAdder `hitbox`. Without a `hitbox`, the Bedrock
player has nothing to hit.

**How to fix:** add a `hitbox` to the furniture (example above), run `/iazip` and convert again.

## The furniture flickers or parts of it disappear

**Why:** the pack comes from an old Shard version.

**How to fix:** convert again on the site, replace the files and restart.

## Furniture on a wall shows as an icon

**Why:** furniture in an item frame (`item_frame`) becomes a 3D model on Bedrock only when the frame
is on the floor. On a wall or ceiling Geyser shows the frame with the item's icon. Warning
`FURNITURE_ITEM_FRAME_WALL`.

**How to fix:** if the furniture must go on a wall, use `entity: item_display` in the config.

## The furniture's animated texture does not move

**Why:** on Bedrock, furniture entities show only the first frame of the texture. Warning
`FURNITURE_TEXTURE_ANIMATION_STATIC`.

**How to fix:** this cannot be configured today.
