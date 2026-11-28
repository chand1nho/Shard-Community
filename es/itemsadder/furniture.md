# Muebles (furniture de ItemsAdder)

[← Volver al índice](README.md)

Los muebles de ItemsAdder (`behaviours: furniture`) aparecen en Bedrock como entidades con el
modelo 3D. Para eso necesitas:
- enviar la carpeta `contents/` al sitio (de ahí Shard lee qué ítems son muebles);
- el **plugin de Shard** y la **extensión de Shard** instalados, con el `bundle.json` del resultado
  en `plugins/Geyser-Spigot/extensions/shard/`.

## El mueble no aparece en Bedrock

**Por qué:** falta alguna de las piezas de arriba, o el modelo del mueble no se convirtió
(aviso `FURNITURE_ITEM_MISSING` o `FURNITURE_NO_TEXTURE`).

**Cómo arreglarlo:**
1. Comprueba que el plugin y la extensión de Shard están instalados y que el `bundle.json` es de la
   última conversión.
2. En la pestaña **Warnings** del sitio, busca el mueble. Con `FURNITURE_ITEM_MISSING`, el modelo no
   está en el `generated.zip`: revisa la ruta del modelo en la config y ejecuta `/iazip`.
3. Convierte de nuevo, reemplaza los archivos y reinicia.

## ¿Por qué mi mueble no tiene colisión?

Puedes atravesar la mesa o la silla, en Bedrock y normalmente también en Java.

**Por qué:** la colisión la hace el **servidor**, no el pack. ItemsAdder pone bloques barrera
alrededor del mueble solo cuando la config tiene `solid: true`. Un `hitbox` solo sirve para hacer
clic y romper, y **no** tiene colisión. Aviso `FURNITURE_SOLID_SERVER`.

**Cómo arreglarlo:** activa `solid` en la config de ItemsAdder:

```yaml
items:
  mi_mesa:
    behaviours:
      furniture:
        entity: item_display
        solid: true          # pone barreras: el mueble pasa a tener colisión
        hitbox:              # área para hacer clic/romper
          length: 1
          width: 1
          height: 1
```

Después ejecuta `/iazip`, convierte de nuevo y reinicia. Geyser traduce las barreras para Bedrock
por sí solo. Revisa los nombres de las claves del `hitbox` en la documentación de ItemsAdder de tu
versión.

## No puedo romperlo ni usarlo en Bedrock

**Por qué:** romper y hacer clic vienen del `hitbox` de ItemsAdder. Sin `hitbox`, el jugador de
Bedrock no tiene nada que golpear.

**Cómo arreglarlo:** añade un `hitbox` al mueble (ejemplo de arriba), ejecuta `/iazip` y convierte
de nuevo.

## El mueble parpadea o se le borran partes

**Por qué:** el pack viene de una versión vieja de Shard.

**Cómo arreglarlo:** convierte de nuevo en el sitio, reemplaza los archivos y reinicia.

## Un mueble en la pared aparece como icono

**Por qué:** un mueble en marco (`item_frame`) se vuelve modelo 3D en Bedrock solo cuando el marco
está en el suelo. En la pared o en el techo Geyser muestra el marco con el icono del ítem. Aviso
`FURNITURE_ITEM_FRAME_WALL`.

**Cómo arreglarlo:** si el mueble tiene que ir en la pared, usa `entity: item_display` en la config.

## La textura animada del mueble no se mueve

**Por qué:** en Bedrock, las entidades de muebles muestran solo el primer fotograma de la textura.
Aviso `FURNITURE_TEXTURE_ANIMATION_STATIC`.

**Cómo arreglarlo:** hoy no se puede configurar.
