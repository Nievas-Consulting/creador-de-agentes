# Creador de agentes y automatizaciones

Esta carpeta tiene un creador: una skill que recibe una tarea del negocio, entiende cómo se hace hoy, decide si conviene un agente, una automatización o ninguno de los dos, y recién ahí lo crea y lo prueba.

## Al abrir la carpeta

- Si la persona escribe **"Instala el creador"**: copia la carpeta `creador/` completa (con `referencias/`) a `.claude/skills/` y a `.agents/skills/` dentro de esta misma carpeta. Crea esas carpetas si no existen. Después confirma en una línea que quedó instalado y pregúntale qué tarea quiere sacarse de encima.
- Si cuenta una tarea ("paso los pedidos a mano", "quiero un agente que cobre"), lee `creador/SKILL.md` y síguelo al pie de la letra, aunque no esté instalado.
- Si no dijo nada todavía, preséntate en una línea y pregúntale qué tarea le gustaría sacarse de encima.

## Dónde está cada cosa

| Lugar | Qué es | Quién escribe |
|---|---|---|
| `creador/` | Las instrucciones del creador y sus referencias. | Nadie: no se modifican. |
| `mi-negocio.md` | La ficha del negocio. Se completa una vez y sirve para todas las tareas. | El creador. |
| `tareas/` | Una carpeta por tarea: cómo se hace hoy, la decisión y lo que se creó. | El creador. |
| Cualquier otro archivo que deje la persona | Planillas, conversaciones, listas, documentos del negocio. | La persona. Tú solo lees. |

## Reglas de la carpeta

- Antes de preguntar algo, revisa `mi-negocio.md`, `tareas/` y los archivos que dejó la persona.
- No borres ni modifiques los archivos que dejó la persona.
- No envíes nada a nadie ni te conectes a ninguna herramienta sin que la persona lo pida.
- No pidas contraseñas, claves ni datos de tarjetas.
- Lo que no sale de un archivo o de una respuesta de la persona, no se afirma.
