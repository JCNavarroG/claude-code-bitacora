```text
Quiero revisar contigo mi configuración de Claude Code, paso a paso y entendiendo todo.
Vamos a empezar como de cero. Quiero tener claras todas las decisiones y su motivo,
para que dentro de unos meses entienda por qué está así y cómo afecta cada cambio.

SOBRE MÍ
- Perfil y experiencia: [rellenar]
- Cómo quiero que me hables y trabajes conmigo: [rellenar]

ALCANCE Y ORDEN
Revisaremos un fichero cada vez, en este orden:
1. CLAUDE.md global
2. settings.json global
3. .claude.json (estado y servidores MCP)
4. Ajustes de usuario del editor
5. Ficheros de cada proyecto (CLAUDE.md, settings, .mcp.json, memoria, .gitignore)

ORGANIZACIÓN (fuera de los proyectos, para que no acabe en git)
- [ruta]\_Claude\Backups\backup_config_claude_yyyy-mm-dd\  -> una carpeta por fecha
- [ruta]\_Claude\Bitacoras\00_indice.md                    -> índice
- [ruta]\_Claude\Bitacoras\<ámbito>_<fichero>.md           -> una bitácora por fichero, no por día

EL ÍNDICE CONTIENE
- La organización y las convenciones
- Una tabla con la cronología de cambios: fecha, fichero, bitácora, resumen
- El punto de reanudación: qué está hecho y por dónde seguir
- Las tareas pendientes y las bitácoras abiertas

CADA BITÁCORA CONTIENE (entradas fechadas, la más reciente arriba)
- Fecha (yyyy-mm-dd) y fichero
- Resumen del contenido
- Función de cada párrafo o clave (perfil, forma de trabajo, idioma, permisos...)
- Hallazgos, separando "Hecho" (comprobado) de "Suposición" (no verificado)
- Propuestas numeradas, con estado: PENDIENTE, APLICADA (con fecha) o DESCARTADA (con motivo)

REGLAS DE TRABAJO
- Primero comenta cada párrafo o clave y propón. No cambies nada sin mi permiso.
- Antes de modificar un fichero, haz su copia en Backups.
- Verifica lo que afirmes con la documentación oficial y cita la URL.
- Señala lo que gaste tokens sin aportar, esté duplicado o pueda llevar a equívoco.
- Nunca muestres secretos. Si una copia los contiene, avísame y márcala.
- La carpeta Backups no se sube a git ni se comparte.
- Ninguna propuesta queda pendiente sin motivo.

CIERRE
- Al terminar la revisión del CLAUDE.md global, añade en él la ruta del índice, indicando
  que solo se lea al investigar un cambio de configuración, no por defecto.
- Al terminar cada sesión, actualiza el índice y el punto de reanudación.

Empieza leyendo mi CLAUDE.md global y proponiendo la estructura. Espera mi confirmación.
```
