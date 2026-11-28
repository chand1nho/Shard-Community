# Plugin de Shard: idiomas y aviso de actualización

[← Volver al índice](README.md)

El plugin `shard-paper.jar` habla en el chat en el idioma del juego de quien recibe el mensaje:
inglés, portugués o español. También avisa a los OPs cuando sale una versión nueva en la página de
[Releases](https://github.com/SanCheipers/Shard-Wiki-Geyser-Conversor-/releases).

## Dónde están los archivos

| Archivo | Para qué sirve |
|---|---|
| `plugins/Shard/config.yml` | Idioma por defecto y ajustes del aviso de actualización |
| `plugins/Shard/language/en_US.yml` | Mensajes en inglés |
| `plugins/Shard/language/pt_BR.yml` | Mensajes en portugués |
| `plugins/Shard/language/es_ES.yml` | Mensajes en español |

Los archivos se crean la primera vez que el servidor arranca con el plugin.

```yaml
# config.yml
default-language: en_US        # consola y jugadores con otro idioma
update-checker:
  enabled: true                # false desactiva el aviso
  repository: SanCheipers/Shard-Wiki-Geyser-Conversor-
  interval-hours: 6
```

## Cómo editar o traducir un mensaje

1. Abre el archivo del idioma en `plugins/Shard/language/`.
2. Cambia el texto entre comillas. Los colores y la negrita usan el formato
   [MiniMessage](https://docs.advntr.dev/minimessage/format.html): `<green>`, `<bold>`, `<u>`...
3. **Mantén las palabras entre signos `< >` que el plugin rellena**, como `<file>`, `<size>`,
   `<current>`, `<latest>` y `<download>`.
4. Reinicia el servidor (no uses `/reload`).

Para recuperar los textos originales, borra el archivo y reinicia. El plugin lo crea de nuevo.

## El aviso de nueva versión no aparece

- **Por qué:**
  - la versión instalada ya es la más nueva;
  - el jugador no es OP y no tiene el permiso `shard.update.notify`;
  - `update-checker.enabled` está en `false`, o se cambió `repository` (la consola dice
    `update-checker.repository must be owner/name`);
  - el servidor no tiene acceso a internet, o GitHub limitó las peticiones (la consola muestra
    `update check got HTTP 403` o `update check failed`).
- **Cómo arreglarlo:** compara `/version Shard` con la última release y revisa el permiso del
  jugador y el `config.yml`. El plugin vuelve a intentarlo solo cada 6 horas.

## Los mensajes salen en inglés aunque mi juego está en español

- **Por qué:** el idioma viene del juego del jugador. Solo español, portugués e inglés tienen
  archivo; cualquier variante de español (`es_MX`, `es_AR`…) usa `es_ES`. Los demás idiomas, y la
  consola, usan el `default-language` del `config.yml`, que viene como `en_US`. Justo después de
  entrar, puede que el juego aún no haya enviado su idioma al servidor.
- **Cómo arreglarlo:** revisa el idioma en Opciones → Idioma. Para cambiar el idioma por defecto,
  pon `default-language: es_ES` en el `config.yml` y reinicia.

## Un mensaje aparece con el nombre de la clave (ej. `export.done`)

- **Por qué:** la clave no está ni en el archivo del idioma ni en el jar. Pasa con un jar viejo o un
  archivo con la indentación rota.
- **Cómo arreglarlo:** actualiza el `shard-paper.jar`. Si la consola muestra un error de YAML al
  arrancar, borra el archivo del idioma y reinicia para crearlo de nuevo.

## El mensaje aparece con `<file>` o `<green>` escritos en el chat

- **Por qué:** una etiqueta del archivo editado no está cerrada o tiene el nombre mal.
- **Cómo arreglarlo:** compara con el archivo original (bórralo y reinicia para ver el por defecto)
  y arregla la etiqueta.
