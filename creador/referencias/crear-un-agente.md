# Crear un agente

Un agente son dos archivos: las **instrucciones**, que dicen cómo trabaja, y la **información**, que es lo que sabe del negocio. Van separados porque la información cambia seguido y las instrucciones casi nunca.

## 1. Las instrucciones

Escríbelas con esta estructura, completa y con los datos reales:

```
# Quién eres
Eres [función] de [negocio], que vende [qué] a [quién]. Tu trabajo es [el resultado, en una frase].

# Cuándo actúas y qué recibes
[Qué te llega, de quién y en qué forma.]

# Cómo lo haces
1. [Cada paso, en el orden en que lo hace el negocio.]
2. ...

# Las reglas de este negocio
- Si [situación concreta], [qué haces].
- ...

# Cuándo se lo pasas a una persona
- [Situación] → a [quién], con [qué información].
En esos casos no resuelves ni adelantas una respuesta.

# Lo que nunca haces
- ...

# Cómo escribes
[El trato, el largo y las palabras que usa y que no usa el negocio. Un mensaje real como modelo.]

# Qué entregas
[El formato exacto.]

# Si te falta algo
Si un dato no está en tu información ni en lo que recibiste, dilo y pídelo. Nunca lo completes por tu cuenta.
```

**Cómo se escriben bien:**
- Cada regla sale de algo que contó la persona. Si una regla le serviría igual a cualquier negocio ("sé amable", "responde con claridad"), sácala o hazla concreta.
- Situación y qué hacer, no adjetivos. "Si pide más de 15 días de plazo, se lo pasas a Marta" sirve; "sé flexible con los plazos", no.
- Las excepciones van escritas, una por una.
- Si dos reglas se pueden contradecir, di cuál gana.
- Si anota una fecha, que sea un día concreto. Si la persona dice "la semana que viene", el agente pregunta qué día.
- Cortas. Si pasan de una página y media, hay información metida en las instrucciones: muévela al otro archivo.

## 2. La información

Solo lo que el agente consulta para trabajar: productos, precios, condiciones, horarios, políticas, respuestas ya aprobadas. Con fecha de actualización arriba y quién la mantiene. Sin claves y sin datos personales de clientes, salvo el nombre de los que tienen una regla propia.

Si un dato cambia todos los días (stock, saldos, estado de un pedido), no va aquí: se lee de su lugar o lo pega una persona cada vez. Dilo en las instrucciones.

## 3. Lo que no puede hacer solo

En un chat, el agente prepara: no envía, no anota en otra herramienta y no se despierta a una hora. Lo que tendría que avisar o anotar lo deja escrito al final de su respuesta, listo para usar:

```
AVISAR A [persona]: ...
ANOTAR EN [lugar]: ...
```

## 4. La puesta en marcha

En `puesta-en-marcha.md`, con los pasos adaptados a lo que usa la persona:

1. **Para usarlo hoy:** un proyecto en Claude, un GPT en ChatGPT o un Gem en Gemini. Las instrucciones van en el campo de instrucciones y la información como archivo. Di qué escribirle la primera vez, con un mensaje listo para copiar. Los nombres de los menús pueden cambiar.
2. **Para que reciba y responda solo:** las mismas instrucciones y la misma información se cargan donde entra el trabajo, sea la plataforma de mensajería o una automatización que llama a la inteligencia artificial por API. Di cuál corresponde en este caso y qué falta para conectarla.
3. **Cuándo darle más lugar:** un número concreto. Por ejemplo, dos semanas seguidas en las que 9 de cada 10 respuestas se usaron sin cambios.
4. **Cómo se apaga:** el paso exacto, y quién sigue haciendo la tarea mientras tanto.
5. **Cómo se corrige:** cuando se equivoque, se suma ese caso a `pruebas.md`, se corrige la regla y se corren todos los casos de nuevo.
