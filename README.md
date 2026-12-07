# Bitácora de configuración para Claude Code

Un prompt para revisar tu configuración de Claude Code fichero a fichero, dejando registrado qué hay escrito, para qué sirve y por qué se cambió.

La idea es la de cualquier servidor en producción: copia antes de tocar y cada cambio con su fecha y su motivo.

## Qué obtienes

- Una copia de cada fichero antes de modificarlo.
- Un índice con la cronología de cambios y el punto donde lo dejaste.
- Una bitácora por fichero, con hechos, suposiciones y propuestas con estado.

## Cómo usarlo

1. Abre [prompt.md](prompt.md) y copia el texto.
2. Rellena `[rellenar]` con tu perfil y tu forma de trabajar.
3. Cambia `[ruta]` por una carpeta que esté fuera de tus proyectos.
4. Pégalo en una conversación nueva de Claude Code.

Las rutas de ejemplo son de Windows. En macOS o Linux, adáptalas.

## Antes de usarlo

- Las copias pueden contener claves o tokens. No las subas a git ni las compartas.
- Si Claude lee un fichero con una clave, esta puede quedar en el historial local de la sesión ([documentación sobre datos](https://code.claude.com/docs/en/data-usage)). Si es real, cámbiala.
- Revisa cada propuesta antes de aceptarla.

## Hasta dónde se ha probado

Probado el 2026-12-07 en Claude Code para VS Code, en Windows 11, con un `CLAUDE.md` de ejemplo con defectos puestos a propósito. Se probó la primera fase (revisión del `CLAUDE.md` global). El resto de ficheros no se ha probado con este texto.

## Licencia

[Creative Commons Atribución 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). Puedes copiarlo y adaptarlo citando este repositorio.
