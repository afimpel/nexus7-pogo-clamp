# Prompt: recuperar una tablet vieja y armarle un soporte para panel

**Español** · [English](prompt.en.md)

Copiá todo lo que está debajo de la línea y pegalo en un asistente de IA que pueda ejecutar comandos en tu PC, por ejemplo [Claude Code](https://claude.com/claude-code). Completá lo que está entre `< >`.

---

Tengo una tablet vieja, <marca y modelo>, que <qué le pasa>. La quiero usar como panel de <Home Assistant u otra cosa>. Trabajá en español.

## Parte 1: recuperarla

- Primero identificá el dispositivo sin modificar nada (`adb`, `fastboot`, `lsusb`). Si hay otros celulares conectados, no los toques.
- Preguntame si hay datos que salvar. No borres ni desbloquees el bootloader sin mi confirmación.
- Antes de flashear, pedime que revise la batería (hinchada, caliente) y que la cargue.
- Usá la imagen oficial del fabricante. Los términos de descarga los acepto yo. Verificá el checksum.
- Si se corta el USB o falla una escritura, pará y decime en qué estado quedó.

## Parte 2: alimentarla y montarla

- Averiguá el pinout de los contactos, decime la fuente y si es oficial, y hacé que lo verifique con un multímetro.
- Solo <tensión> en los contactos, con fusible.
- Hacé un diagrama de conexión.

## Parte 3: modelos 3D

- OpenSCAD paramétrico: <soporte de pared / escritorio / pinza>, con <conectores>.
- Las medidas que no tengas, marcalas como estimadas. Pedime las que falten diciendo desde dónde medir, o una foto con regla.
- Si no entendés una forma, mostrame un dibujo en texto y confirmá antes de modelar.
- Cada cambio es una versión nueva (`-v2`, `-v3`): no pises archivos.
- Mostrame un render y revisalo antes de entregar. Ofrecé una pieza de prueba chica.
- No digas que algo funciona si no se imprimió ni se probó.
