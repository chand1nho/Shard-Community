# Sonidos

[← Volver al índice](README.md)

## El sonido custom no suena en Bedrock

**Por qué:** Geyser envía el sonido con su nombre de Java (`mi_ns:evento`). Si el pack de Bedrock no
tiene un sonido con ese nombre, el jugador no oye nada.

**Cómo arreglarlo:**
1. Convierte de nuevo en el sitio, reemplaza el pack y reinicia.
2. En la pestaña **Warnings**, busca avisos `SOUND_*`:
   - `SOUND_FILE_MISSING`: el `.ogg` no está en el resource pack. Comprueba que está en
     `assets/<ns>/sounds/`.
   - `SOUND_EVENT_REFERENCE`: la entrada apunta a otro evento (`type: "event"`), que no se
     convierte. Apunta directamente al archivo.
   - `SOUND_VANILLA_OVERRIDE`: reemplazar un sonido vanilla (`assets/minecraft/sounds.json`) no
     funciona en Bedrock, que usa otros nombres.
3. Prueba en el juego con `/playsound <ns>:<evento> master <jugador de Bedrock>`.

## El sonido suena con otro volumen o alcance que en Java

**Por qué:** en Java el alcance es por archivo (`attenuation_distance`); en Bedrock es por evento.
Shard usa el mayor alcance del evento. En Bedrock el volumen sigue el control de "Criaturas
amistosas".

**Cómo arreglarlo:** en el `sounds.json` de Java, usa el mismo `attenuation_distance` en todos los
archivos del evento.
