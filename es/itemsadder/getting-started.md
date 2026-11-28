# Primeros pasos

[← Volver al índice](README.md)

## Qué necesitas

- Un servidor **Paper** con **ItemsAdder** y **Geyser-Spigot**.
- Los dos archivos de Shard de la página de
  [Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases):
  - `shard-paper.jar`: el plugin;
  - `shard-geyser-extension.jar`: la extensión de Geyser.

Los ítems y bloques funcionan solo con el pack convertido. **Los muebles y los tridentes lanzados**
necesitan el plugin y la extensión. El `/shard export` necesita solo el plugin.

## Instalar Shard en el servidor

1. Apaga el servidor.
2. Pon `shard-paper.jar` en `plugins/`.
3. Pon `shard-geyser-extension.jar` en `plugins/Geyser-Spigot/extensions/`.
4. Enciende el servidor. El plugin crea la carpeta `plugins/Shard/`.

Cambia siempre los dos jars juntos, de la misma versión.

## Qué enviar al sitio

**La forma más fácil: un solo zip.** Con el plugin de Shard en el servidor:

1. Ejecuta `/iazip` y espera a que ItemsAdder termine.
2. Ejecuta `/shard export` (desde la consola, o como jugador con el permiso `shard.export`, que los
   OPs tienen por defecto).
3. Toma `plugins/Shard/export/shard-export.zip` y envía solo ese archivo al sitio.

El zip lleva solo lo necesario: el `generated.zip`, la carpeta `contents/` de ItemsAdder (configs de
los ítems y resource packs) y el `items_ids_cache.yml`. **No** incluye el `config.yml` de ningún
plugin, datos de jugadores ni el resto de la carpeta `storage/`.

**Sin el plugin**, añade los archivos uno por uno (arrástralos o usa los botones):

| Qué | Dónde está en el servidor | ¿Hace falta? |
|---|---|---|
| `generated.zip` | `plugins/ItemsAdder/output/` | Siempre. Ejecuta `/iazip` antes para que esté al día |
| Carpeta `contents/` | `plugins/ItemsAdder/contents/` | Recomendado. Sin ella Shard no sabe el material de cada ítem, ni qué ítems son muebles |
| `items_ids_cache.yml` (en la carpeta `storage/`) | `plugins/ItemsAdder/storage/` | Solo si tienes lanzas. Ver [spear.md](spear.md) |

Después haz clic en **Convert** y en **Download result (.zip)** (el sitio está en inglés y portugués). La conversión se hace en tu
navegador y ningún archivo sale de tu ordenador.

## Dónde va cada archivo del resultado

Abre el `.zip` descargado y copia:

| Archivo del resultado | Dónde va |
|---|---|
| `<nombre del pack>.zip` | `plugins/Geyser-Spigot/packs/` |
| `custom_mappings/*.json` | `plugins/Geyser-Spigot/custom_mappings/` |
| `bundle.json` y `report.json` | `plugins/Geyser-Spigot/extensions/shard/` |
| Carpeta `java_fix/` (solo a veces) | Ver [Corrección del pack Java](#corrección-del-pack-java-carpeta-java_fix) |

Después **reinicia el servidor**. Un `/reload` no recarga Geyser bien.

## Cambié algo y nada cambió en Bedrock

**Por qué:** Geyser lee el pack, los mappings y la extensión solo cuando el servidor arranca.
Además, el cliente de Bedrock guarda el pack viejo en caché.

**Cómo arreglarlo:**
1. Ejecuta `/iazip` en ItemsAdder para generar un `generated.zip` nuevo.
2. Convierte de nuevo en el sitio y reemplaza **todos** los archivos (pack, `custom_mappings/`,
   `bundle.json`, `report.json`).
3. **Reinicia el servidor.**
4. En Bedrock, sal y vuelve a entrar. Si nada cambia, borra la caché de packs del cliente
   (Configuración → Almacenamiento → datos en caché).

## Corrección del pack Java (carpeta `java_fix/`)

El resultado tiene una carpeta `java_fix/` solo cuando ItemsAdder genera algo mal para **Java**
(lanzas y tridentes con modelo). Bedrock funciona sin ella, pero los jugadores de Java ven el ítem
vanilla, al revés o morado.

**Cómo instalarla:**
1. Copia lo que hay en `java_fix/assets/` a
   `plugins/ItemsAdder/contents/shard_java_fix/resourcepack/assets/` (crea las carpetas).
2. Si `java_fix/` tiene algo más que `assets/` (por ejemplo `pack.mcmeta` y
   `shard_overlay_1_21_4_plus/`), cópialo a `plugins/Shard/java_pack/`.
3. Solo si hiciste el paso 2: en `plugins/ItemsAdder/config.yml`, añade esa carpeta a la lista de
   packs que ItemsAdder junta:

   ```yaml
   resource-pack:
     zip:
       merge_other_plugins_resourcepacks_folders:
       # deja lo que ya está en la lista y añade:
       - Shard/java_pack
   ```

   Reinicia el servidor (o ejecuta `/iareload`) para que ItemsAdder lea la config nueva.
4. Ejecuta **`/iazip`**. Los jugadores de Java tienen que salir, volver a entrar y aceptar el pack
   nuevo.

Cada vez que conviertas de nuevo, borra las carpetas `shard_java_fix` y `Shard/java_pack`, copia las
nuevas y ejecuta `/iazip`. **No dejes de copiarlas:** sin ellas, el siguiente `/iazip` genera el
pack de Java sin la corrección.

## Avisos del informe

El sitio muestra los avisos en la pestaña **Warnings**, y lo mismo va en el `report.json`. Cada aviso
tiene un código. Estos piden que hagas algo:

| Código | Qué significa | Qué hacer |
|---|---|---|
| `ITEM_MODEL_MISSING` | El modelo o la textura del ítem no está en el pack | Revisa la ruta del modelo en la config de IA, ejecuta `/iazip` y convierte de nuevo |
| `ITEM_BASE_UNKNOWN` | Shard no conoce el material Java del ítem | Envía también la carpeta `contents/` |
| `ITEM_STATE_SKIPPED` | Un estado (tensando, apuntando, bloqueando…) apunta a un modelo que no existe o no es 3D | Crea el modelo que falta o quita el estado de la config |
| `JAVA_FIX_ITEM_DEFINITION` | El resultado trae una corrección Java para lanzas | Instala la carpeta [`java_fix/`](#corrección-del-pack-java-carpeta-java_fix) |
| `JAVA_FIX_TRIDENT_HAND` | El resultado trae una corrección Java para tridentes | Instala la carpeta [`java_fix/`](#corrección-del-pack-java-carpeta-java_fix) |
| `JAVA_IA_LEGACY_CONFIG` | Tridente o lanza en el formato viejo `resource:`, que IA genera mal para Java | Cambia la config: ver [trident.md](trident.md#en-java-el-tridente-queda-bajo-se-entierra-en-el-suelo-o-muestra-un-cubo-morado) o [spear.md](spear.md#en-java-la-lanza-tiene-su-modelo-en-el-inventario-y-en-el-suelo-pero-es-vanilla-en-la-mano) |
| `PROJECTILE_CONVERTED` | El tridente lanzado volará con el modelo del ítem | Instala el plugin y la extensión de Shard |
| `FURNITURE_SOLID_SERVER` | La colisión del mueble viene del servidor | Ver [furniture.md](furniture.md) |
| `FURNITURE_ITEM_MISSING` | El mueble no tiene modelo convertido y es invisible en Bedrock | Ver [furniture.md](furniture.md#el-mueble-no-aparece-en-bedrock) |
| `SOUND_*` | Un sonido custom no se convirtió | Ver [sounds.md](sounds.md) |

Estos son solo informativos (no hay nada que hacer):

| Código | Qué significa |
|---|---|
| `ITEM_DISPLAY_CONTEXT_HAND` | El ítem se ve distinto en el inventario o en el suelo; solo se convirtió el aspecto en la mano |
| `ITEM_SPECIAL_FLIP_DROPPED` | Shard deshizo el "giro" que IA copia del tridente vanilla, para que el ítem no quede al revés |
| `ITEM_BASE_RETARGETED` | Shard encontró el número real de la lanza en `items_ids_cache.yml` |
| `ITEM_DISPLAY_CONTEXT_VANILLA_HAND` | IA puso el modelo vanilla en la mano; Shard usó el tuyo |
| `JAVA_FIX_SKIPPED` | ItemsAdder ya genera el archivo correcto; no hay corrección que instalar |

## Activar el log de depuración

Crea un archivo vacío llamado `debug` (sin extensión) en `plugins/Shard/` y reinicia. La consola
muestra entonces líneas `debug: ...`, por ejemplo `trident <id> carrier <id> -> projectile:...`
cuando se lanza un tridente con modelo. Si esa línea no aparece, el ítem no se reconoció (ver
[trident.md](trident.md#el-tridente-es-invisible-al-lanzarlo)). Borra el archivo para desactivarlo.

## El `/shard export` dio error

**`No se encontró el generated.zip de ItemsAdder`**

- **Por qué:** ItemsAdder aún no generó el pack, o está en otra carpeta. El comando busca en
  `plugins/ItemsAdder/output/generated.zip`.
- **Cómo arreglarlo:** ejecuta `/iazip`, espera el mensaje de fin de ItemsAdder y ejecuta
  `/shard export` de nuevo.

**`Unknown command`**

- **Por qué:** el `shard-paper.jar` del servidor es viejo, o el servidor no se reinició después de
  cambiar el jar.
- **Cómo arreglarlo:** actualiza el `shard-paper.jar` en `plugins/` y reinicia el servidor (no uses
  `/reload`).

**El sitio dice que la versión del export es más nueva de lo que soporta**

- **Por qué:** el plugin es más nuevo que el sitio.
- **Cómo arreglarlo:** recarga el sitio (Ctrl+F5) para obtener la versión nueva. Si sigue pasando,
  envía los archivos uno por uno, como en la tabla de [Qué enviar](#qué-enviar-al-sitio).

## Actualizar Shard

Cuando sale una versión nueva, los OPs reciben un aviso en el chat con el enlace de descarga (ver
[plugin.md](plugin.md)).

1. Descarga los dos jars nuevos de la página de
   [Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases).
2. Apaga el servidor y reemplaza `plugins/shard-paper.jar` y
   `plugins/Geyser-Spigot/extensions/shard-geyser-extension.jar`.
3. Si las notas de la versión lo piden, convierte de nuevo en el sitio y reemplaza los archivos del
   resultado.
4. Enciende el servidor. Tus archivos en `plugins/Shard/` (idiomas, `config.yml`) se mantienen.
