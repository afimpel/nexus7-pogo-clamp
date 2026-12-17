# Prompt lite: destrabar un Android colgado

**Español** · [English](prompt_lite.en.md)

La versión corta, solo para revivir la tablet (el resto del proyecto está en [`prompt.md`](prompt.md)). Copiá lo que está debajo de la línea y pegalo en un asistente de IA que pueda ejecutar comandos en tu PC, por ejemplo [Claude Code](https://claude.com/claude-code). Antes, conectala por USB y completá lo que está entre `<...>`.

---

Tengo una <marca y modelo> con Android que <qué hace: queda en el logo, se reinicia, se apaga>. Está conectada por USB. Quiero que vuelva a arrancar. Trabajá en español.

1. Identificala sin modificar nada (`lsusb`, `adb devices`, `fastboot devices`). Si hay otros celulares conectados, no los toques.
2. Preguntame si hay datos que salvar. Antes de borrar o desbloquear el bootloader, pedime confirmación.
3. Pedime que revise la batería (hinchada, caliente) y que la cargue. Usá un buen cable, directo a la PC.
4. Probá primero lo que no borra nada (reinicio forzado, borrar caché desde recovery).
5. Si no alcanza, usá la imagen oficial del fabricante. Los términos de descarga los acepto yo. Verificá el checksum y flasheá partición por partición. Si `fastboot -w` falla al formatear, armá las imágenes vacías y flashealas.
6. Si se corta el USB o falla una escritura, pará y decime en qué estado quedó.
7. No la des por arreglada hasta que arranque (`sys.boot_completed=1`) y siga estable 5 minutos.
