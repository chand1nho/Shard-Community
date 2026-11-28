# Lanza con modelo

[← Volver al índice](README.md)

Minecraft 26.x tiene lanzas (`WOODEN_SPEAR` … `NETHERITE_SPEAR`). En ItemsAdder, un ítem con
`material: NETHERITE_SPEAR` (u otra lanza) usa esa base. Para el tridente lanzable, ver
[trident.md](trident.md).

## La lanza aparece sin mi modelo (textura vanilla)

**Por qué:** ItemsAdder pone el modelo de la lanza en la lista de otro ítem. El número que el ítem
usa de verdad está solo en `plugins/ItemsAdder/storage/items_ids_cache.yml`, y sin ese archivo
Shard no sabe cuál es.

**Cómo arreglarlo:**
1. En el sitio, envía también la carpeta `plugins/ItemsAdder/storage/` (o solo el archivo
   `items_ids_cache.yml`), junto con el `generated.zip` y la carpeta `contents/`.
2. En la pestaña **Warnings**, la lanza debería aparecer con `ITEM_BASE_RETARGETED`. Sin ese aviso,
   el archivo no se envió o no tiene el ítem: ejecuta `/iazip` y envía el archivo de nuevo.
3. Reemplaza el pack y los `custom_mappings/` y reinicia.

## En Java la lanza sigue vanilla

**Por qué:** es el mismo problema de arriba, pero en el pack de Java. ItemsAdder no genera el
archivo que le dice al cliente Java que ese número usa tu modelo. Aviso `JAVA_FIX_ITEM_DEFINITION`.

**Cómo arreglarlo:**
1. Instala la carpeta [`java_fix/`](getting-started.md#corrección-del-pack-java-carpeta-java_fix)
   del resultado.
2. Ejecuta **`/iazip`**.
3. Vuelve a entrar en Java y acepta el pack nuevo.

Si aparece `JAVA_FIX_SKIPPED`, tu ItemsAdder ya genera ese archivo y no hay nada que instalar.

## En Java la lanza tiene su modelo en el inventario y en el suelo, pero es vanilla en la mano

**Por qué:** el ítem usa el formato viejo de ItemsAdder (`resource:` con `generate: false` y
`model_path`). En ese formato IA usa tu modelo solo en el inventario, en el suelo y en marcos. En la
mano pone la lanza vanilla. Aviso `JAVA_IA_LEGACY_CONFIG`.

**Cómo arreglarlo:**
1. Cambia el ítem en la config de ItemsAdder (`contents/<tu pack>/configs/...yml`). Reemplaza el
   bloque `resource:` por `material` y `graphics`, usando tu `model_path`:

   Antes:
   ```yaml
   items:
     mi_lanza:
       resource:
         material: NETHERITE_SPEAR
         generate: false
         model_path: item/mi_lanza
   ```

   Después:
   ```yaml
   items:
     mi_lanza:
       material: NETHERITE_SPEAR
       graphics:
         models:
           normal: item/mi_lanza
   ```

   Guarda una copia del archivo original.
2. Ejecuta **`/iazip`**, convierte de nuevo en el sitio y reemplaza los archivos (incluida
   `java_fix/`).
3. Reinicia el servidor, entra en Java y acepta el pack nuevo.

## La lanza no tiene animación en Bedrock

**Por qué:** las poses de lanza de Bedrock (sostener y atacar) necesitan una etiqueta que Shard
añade al mapping de cada ítem con base `*_SPEAR`.

**Cómo arreglarlo:** convierte de nuevo en el sitio y reemplaza los `custom_mappings/`. Este caso
aún no está confirmado en el juego; si la lanza sigue sin moverse, envía una captura y el
`report.json`.
