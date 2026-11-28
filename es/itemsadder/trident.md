# Tridente lanzable con modelo

[← Volver al índice](README.md)

En ItemsAdder, un ítem con `material: TRIDENT` se vuelve un tridente lanzable. Shard convierte el
modelo en la mano, el modelo en vuelo y la pose al cargar el lanzamiento. Para las lanzas cuerpo a
cuerpo (`*_SPEAR`), ver [spear.md](spear.md).

Primero, comprueba que enviaste al sitio el `generated.zip` **y** la carpeta `contents/`
(ver [getting-started.md](getting-started.md#qué-enviar-al-sitio)).

## En Bedrock

### El modelo desaparece y aparece el tridente vanilla

**Por qué:** el archivo de mappings o el pack no son de la última conversión, o el servidor no se
reinició.

**Cómo arreglarlo:** ejecuta `/iazip`, convierte de nuevo en el sitio, reemplaza el pack y los
`custom_mappings/` y reinicia el servidor.

### El tridente es invisible al lanzarlo

El tridente golpea y hace daño, pero no se ve nada volando.

**Por qué:** ItemsAdder controla el tridente lanzado por paquetes, y Geyser ni siquiera sabe que
existe. El plugin y la extensión de Shard dibujan el modelo en vuelo para Bedrock.

**Cómo arreglarlo:**
1. Instala el **plugin de Shard** (Paper) y la **extensión de Shard** (Geyser). Hacen falta los dos.
2. Pon el `bundle.json` del resultado en `plugins/Geyser-Spigot/extensions/shard/`.
3. Comprueba en la pestaña **Warnings** del sitio que el ítem tiene `PROJECTILE_CONVERTED`.
4. Reinicia el servidor.
5. Si sigue sin aparecer, activa el [log de depuración](getting-started.md#activar-el-log-de-depuración)
   y lánzalo. Deberías ver `trident ... carrier ... -> projectile:...`. Sin esa línea, el
   `bundle.json` instalado es de una conversión vieja: convierte de nuevo y reemplaza los archivos.

### El tridente no se levanta al cargar el lanzamiento

**Por qué:** la pose de carga se hace en la conversión. Si el ítem tiene un modelo de apuntar
(`<modelo>_throwing`) que no está en el pack, aparece el aviso `ITEM_STATE_SKIPPED` y Shard usa el
modelo normal levantado.

**Cómo arreglarlo:** si quieres tu propio modelo de apuntar, crea el archivo que falta (ej.
`staff_2_throwing.json`) en ItemsAdder, ejecuta `/iazip` y convierte de nuevo. Si no, no hay nada
que hacer.

### Solo se levanta en primera persona

Los demás jugadores no lo ven levantado en tercera persona.

**Por qué:** es un bug de Geyser 2.12 con tridentes custom. La corrección está en el
[PR GeyserMC/Geyser#6759](https://github.com/GeyserMC/Geyser/pull/6759), que aún no salió.

**Cómo arreglarlo:** no hay nada que configurar. Cuando salga una versión de Geyser con la
corrección, actualiza Geyser y funcionará sin convertir de nuevo.

## En Java

Los problemas de abajo pasan solo a los jugadores de **Java**: ItemsAdder genera archivos mal para
el tridente custom. Shard envía la corrección en la carpeta `java_fix/` del resultado.

### En Java el tridente queda bajo, se entierra en el suelo o muestra un cubo morado

En la mano queda bajo en la pantalla, en tercera persona se entierra en el suelo y, al cargar,
aparece un cubo morado. En Bedrock el mismo ítem está bien. Aviso `JAVA_IA_LEGACY_CONFIG`.

**Por qué:** el ítem usa el formato viejo de ItemsAdder (`resource:` con `generate: false` y
`model_path`). En ese formato IA pone el modelo al revés y apunta la pose de carga a un modelo que
no existe (el cubo morado).

**Cómo arreglarlo:**
1. Cambia el ítem en la config de ItemsAdder (`contents/<tu pack>/configs/...yml`). Reemplaza el
   bloque `resource:` por `material` y `graphics`, usando tu `model_path` en lugar de
   `item/staff_2`:

   Antes:
   ```yaml
   items:
     staff_2:
       display_name: Bastón
       resource:
         material: TRIDENT
         generate: false
         model_path: item/staff_2
   ```

   Después:
   ```yaml
   items:
     staff_2:
       display_name: Bastón
       material: TRIDENT
       graphics:
         icon: shard_fix/item/staff_2_icon
         models:
           normal: shard_fix/item/staff_2
           throwing: shard_fix/item/staff_2_throwing
   ```

   Guarda una copia del archivo original. Los modelos `shard_fix/...` vienen en la carpeta
   `java_fix/` de Shard.
2. Ejecuta `/iazip`, envía al sitio el `generated.zip` nuevo y la carpeta `contents/` y convierte.
3. Instala la carpeta [`java_fix/`](getting-started.md#corrección-del-pack-java-carpeta-java_fix)
   del resultado, incluida la línea `Shard/java_pack` en el `config.yml` de ItemsAdder.
4. Reinicia el servidor y ejecuta **`/iazip`** otra vez.
5. Entra en Java, acepta el pack nuevo y prueba en primera y tercera persona.

Si el ítem ya usaba el formato `graphics` y queda al revés en la mano o morado/negro en el
inventario, el `icon` apunta a un modelo. Usa exactamente el formato "Después" de arriba.

### En Java el tridente queda plano en el suelo y en el inventario

**Por qué:** el icono 3D del tridente está en la parte de `java_fix/` fuera de `assets/`.
ItemsAdder junta esa parte solo cuando la carpeta `Shard/java_pack` está en la lista
`merge_other_plugins_resourcepacks_folders` de su `config.yml`.

**Cómo arreglarlo:**
1. Sigue la [instalación de `java_fix/`](getting-started.md#corrección-del-pack-java-carpeta-java_fix),
   pasos 2 y 3.
2. Reinicia el servidor (o `/iareload`) y ejecuta **`/iazip`**.
3. Para comprobarlo, abre `plugins/ItemsAdder/output/generated.zip` y mira que:
   - existe la carpeta `shard_overlay_1_21_4_plus/`;
   - el `pack.mcmeta` del zip tiene una entrada con `"directory":"shard_overlay_1_21_4_plus"`.

Si falta alguna de las dos, ItemsAdder no juntó la carpeta. Revisa la ruta en la lista del
`config.yml` (es relativa a `plugins/`).

### En Java el tridente lanzado vuela torcido, se clava al revés o entra en el bloque

**Por qué:** la pose del tridente en vuelo viene del modelo de la mano que Shard genera en
`java_fix/`. Una carpeta `java_fix/` de una conversión vieja tiene la pose vieja.

**Cómo arreglarlo:** convierte de nuevo en el sitio, borra las carpetas `shard_java_fix` y
`Shard/java_pack`, copia las nuevas, ejecuta **`/iazip`** y vuelve a entrar en Java. Lanza el
tridente custom y uno vanilla en la misma dirección: los dos deberían clavarse con la punta en el
bloque y el resto fuera.

Shard encuentra solo la punta fina del modelo y la pone al frente. Si tu modelo tiene la "punta" en
el extremo grueso (un hacha, por ejemplo), puede clavarse al revés.
