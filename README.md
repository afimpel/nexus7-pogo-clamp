# nexus7

**Español** · [English](README.en.md)

<p align="center">
  <img src="docs/portada.png" alt="nexus7: Nexus 7 2012, pinza para los contactos laterales">
</p>

Proyecto para reusar una **Nexus 7 2012 Wi-Fi** (`grouper`) como panel de Home Assistant: alimentarla por los contactos laterales y armarle soportes impresos en 3D.

## La versión oficial de Android

Google publica la imagen de fábrica:

1. Entrá a [developers.google.com/android/images](https://developers.google.com/android/images) y aceptá los términos (**Acknowledge**).
2. Buscá **"nakasi" for Nexus 7 (Wi-Fi)**. La `nakasig` es la de 3G.
3. Bajá la **5.1.1 (LMY47V)**: `nakasi-lmy47v-factory-5a0bb059.zip`.
4. Compará su SHA-256 con el que publica esa fila.

## Contactos laterales

<p align="center">
  <img src="docs/pinout.png" alt="Pinout de los cuatro contactos laterales" width="80%">
</p>

El pinout sale de reportes de la comunidad, no de ASUS. **Verificalo con un multímetro antes de dar tensión.** Solo 5 V: más que eso quema la tablet.

Si la tapa o la pantalla de la tablet están levantadas, la batería está hinchada: no la cargues ni la dejes enchufada.

| Solo alimentación | Alimentación y audio |
|---|---|
| ![Conexión de alimentación](docs/conexion-alimentacion.png) | ![Conexión de alimentación y audio](docs/conexion-audio.png) |

Con una fuente de PC: **rojo = +5 V**, **negro = GND**. El amarillo es de 12 V, **no usar**.

## Impresión 3D

### Pinza en C

[`STL/pinza-c.stl`](STL/pinza-c.stl): cruza la tablet de canto a canto, con trabas, y apoya 4 cables Dupont en los contactos. Tiene grabados `+` y `−`.

- El `+` va hacia la punta del micro-USB.
- El borde de la pinza queda a unos 23 mm de esa punta.
- Imprimir acostada sobre el perfil en C, sin soportes, en PETG.
- La separación entre el contacto 1 y el 4 (10,5 mm) está medida. El ancho de la tablet (120 mm) y la distancia desde el extremo del micro-USB son estimados: medí antes.
- Los Dupont no tienen resorte. Comprobá continuidad y que no haya puentes antes de conectar los 5 V.

## Prompt

¿Querés hacer algo parecido con un asistente de IA? Mirá [`prompt.md`](prompt.md), o [`prompt_lite.md`](prompt_lite.md), la versión corta para destrabar Android, apta para casi cualquier tablet Android. Solo se probó con la Nexus 7: los pasos de flasheo asumen `fastboot`, y en equipos que usan otra herramienta (Samsung o varios con MediaTek, por ejemplo) el asistente va a tener que adaptarlos.

## Versiones

| Release | Rama | Qué trae |
|---|---|---|
| [`n7-202612-v1.0.1`](https://github.com/afimpel/nexus7-pogo-clamp/releases/tag/n7-202612-v1.0.1) | [`version1.0`](https://github.com/afimpel/nexus7-pogo-clamp/tree/version1.0) | El prompt lite pasa a ser solo para destrabar Android, con su alcance aclarado en el README. |
| [`n7-202612-v1.0.0`](https://github.com/afimpel/nexus7-pogo-clamp/releases/tag/n7-202612-v1.0.0) | [`version1.0`](https://github.com/afimpel/nexus7-pogo-clamp/tree/version1.0) | Pinza en C para los contactos laterales, pinout, diagramas de conexión y cómo conseguir el Android oficial. |

Todas las versiones, en [`docs/versions.md`](docs/versions.md).

- **Releases:** la lista completa está en [Releases](https://github.com/afimpel/nexus7-pogo-clamp/releases) y el detalle de cada una en [`CHANGELOG.md`](CHANGELOG.md). La versión está en [`VERSION`](VERSION).
- **Ramas:** cada versión mayor tiene su rama `versionN.0`, que apunta a su último release; `main` es lo último, aunque no esté publicado.
- **Publicar un release:** [`docs/make_release.md`](docs/make_release.md).

## Licencia

[GNU GPL versión 3](LICENSE) (copyleft): podés usarlo, cambiarlo y compartirlo, siempre con el código y bajo la misma licencia.
