# Sounds

[← Back to the index](README.md)

## The custom sound does not play on Bedrock

**Why:** Geyser sends the sound with its Java name (`my_ns:event`). If the Bedrock pack has no
sound with that name, the player hears nothing.

**How to fix:**
1. Convert again on the site, replace the pack and restart.
2. In the **Warnings** tab, look for `SOUND_*` warnings:
   - `SOUND_FILE_MISSING`: the `.ogg` is not in the resource pack. Check that it is in
     `assets/<ns>/sounds/`.
   - `SOUND_EVENT_REFERENCE`: the entry points to another event (`type: "event"`), which is not
     converted. Point straight to the file.
   - `SOUND_VANILLA_OVERRIDE`: replacing a vanilla sound (`assets/minecraft/sounds.json`) does not
     work on Bedrock, which uses other names.
3. Test in game with `/playsound <ns>:<event> master <Bedrock player>`.

## The sound plays at a different volume or range than on Java

**Why:** on Java the range is per file (`attenuation_distance`); on Bedrock it is per event. Shard
uses the event's largest range. On Bedrock the volume follows the "Friendly Creatures" slider.

**How to fix:** in the Java `sounds.json`, use the same `attenuation_distance` for every file of
the event.
