# Crear una automatización

Una automatización hace siempre lo mismo cuando pasa algo: toma datos de un lugar, aplica reglas y los deja en otro.

## 1. Dónde corre

Elige la primera que alcance y dilo en una línea:

1. **Lo que ya trae su herramienta:** reglas del correo, recordatorios de la agenda, respuestas automáticas, informes programados. No suma nada que mantener.
2. **n8n** (o Make o Zapier, si ya lo usan): para unir dos o más herramientas. n8n corre en su nube, con un abono, o en un servidor propio.

No inventes funciones. Si no pudiste verificar que la herramienta lo hace, dilo y di dónde se mira. Nunca digas un precio: di cómo se cobra (por mes, por uso) y que se mira en la página oficial.

## 2. El flujo, en palabras

Antes de armar nada, escribe `flujo.md`:

```
CUÁNDO ARRANCA: [qué pasa, o a qué hora y qué días, con la zona horaria]
1. Toma [qué datos] de [dónde]
2. Si [regla] → [qué hace]. Si no → [qué hace]
3. Deja [qué] en [dónde]
4. Avisa a [quién] por [dónde]

SI FALTA UN DATO: [qué hace]
SI LLEGA REPETIDO: [cómo lo reconoce y qué hace]
SI UNA HERRAMIENTA NO RESPONDE: [a quién avisa y con qué]
NUNCA: [lo que no hace]
```

Los últimos cuatro renglones son los que separan una automatización que dura de una que se rompe la primera semana. Siempre van.

## 3. El flujo armado para n8n

Si corre en n8n, entrega también `flujo-n8n.json`, para importar:

- Un JSON válido, con `name`, `nodes`, `connections` y `settings`. Con `"active": false`: nace apagado.
- Usa los nodos estándar (`n8n-nodes-base.*`). No inventes nodos ni opciones. Si no estás seguro de un nodo, usa `httpRequest` contra la API oficial, o deja ese paso explicado en `flujo.md` para armarlo a mano y dilo.
- **Todo lo que hay que cambiar va en un solo nodo `Configuración`, al principio:** enlaces, nombres de pestañas, correos, días, topes. El resto del flujo lo lee de ahí.
- Ninguna clave escrita. Las credenciales las crea la persona dentro de n8n.
- Cada nodo con un nombre que diga qué hace ("Leer los pedidos nuevos"), no el que viene por defecto.
- Lo que va para un cliente queda como **borrador** o como aviso interno, hasta que la persona apruebe que salga solo.
- Un tope de cuántos procesa por corrida.
- Una marca de "ya procesado" en el origen, para que nada salga dos veces. Son dos marcas: "en proceso" **antes** del primer paso que copia o avisa, y "listo" **después** del último. Si algo se corta en el medio, la fila queda "en proceso": el flujo no la vuelve a tomar y le avisa a una persona para que la mire.
- **El aviso de falla** va en un flujo aparte, con el nodo `Error Trigger`, y se elige en la configuración del primero. No puede leer el nodo `Configuración`, así que el correo de aviso se carga ahí también. Explícalo en la puesta en marcha.

Antes de entregarlo, revísalo: que el JSON se pueda leer, que cada conexión apunte a un nodo que existe con ese nombre exacto, que ningún nodo quede suelto, que las ramas del "sí" y del "no" no estén cambiadas y que cada dato que se usa salga de un nodo anterior. Si puedes ejecutar código, compruébalo con código y corre la lógica con los casos. Lo que no pudiste probar (la conexión con cada herramienta) dilo con todas las letras: se prueba al importarlo.

Si la persona usa Make o Zapier, entrega `flujo.md` con cada módulo, qué se elige y qué campo va en cada lugar.

## 4. La puesta en marcha

En `puesta-en-marcha.md`, de a un paso:

1. **Importarlo:** en n8n, flujo nuevo y, en el menú, la opción de importar desde un archivo.
2. **Conectar las cuentas:** qué credencial pide cada nodo. Las claves las carga la persona y no se pegan en ningún chat.
3. **Completar la Configuración:** una tabla con cada dato y qué va.
4. **Probarlo apagado:** ejecutarlo a mano con dos o tres filas de prueba, con los datos de alguien del equipo y nunca con un cliente. Qué tiene que verse en cada lugar.
5. **Prenderlo**, cuando la prueba salió bien.
6. **Cómo se apaga** y quién hace la tarea mientras tanto.
7. **La primera semana:** qué mirar cada día para saber que anda. Un control simple es comparar cuántos entraron y cuántos salieron.
