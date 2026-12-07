---
name: indice
description: "Índice de los 22 formularios (parte 2 de 3) de violencia de género y delitos en la familia (Sección de Violencia sobre la Mujer, orden de protección, quebrantamiento, maltrato habitual, abandono de familia, impago de pensiones, sustracción de menores). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Violencia de género y delitos en la familia: índice de formularios (parte 2 de 3)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-violencia-de-genero-espana-parte-2:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 2 de 3** de «Violencia de género, órdenes de protección e impago de pensiones · España». Aquí están: Escritos de acusación, Escritos de defensa. Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-violencia-de-genero-espana` (Conformidad, Recursos e impugnaciones, Querellas y denuncias); `modelos-violencia-de-genero-espana-parte-3` (Medidas cautelares y protección, Resoluciones, actas y documentos, Solicitudes y escritos de trámite). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Escritos de acusación (11)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 115 | Lesiones al animal de la pareja: escrito de acusación | 2023 | `lesiones-animal-pareja-escrito-acusacion-115` |
| 283 | Tentativa de asesinato con agravantes de parentesco y de género: calificación de la acusación | 2021 | `tentativa-asesinato-agravantes-parentesco-genero-283` |
| 290 | Sustracción de menores: escrito de acusación | 2021 | `sustraccion-menores-escrito-acusacion-290` |
| 484 | Inutilizar dispositivos electrónicos de control (violencia de género): acusación | 2019 | `inutilizar-dispositivos-electronicos-control-violencia-484` |
| 512 | Quebrantamiento de condena (prohibición de comunicación online): acusación | 2019 | `quebrantamiento-condena-prohibicion-comunicacion-online-512` |
| 804 | Matrimonio ilegal: acusación | 2016 | `matrimonio-ilegal-acusacion-804` |
| 809 | Entrega de menor por precio para alterar la filiación: acusación | 2016 | `entrega-menor-precio-alterar-filiacion-acusacion-809` |
| 812 | Impago de prestaciones por separación, divorcio o nulidad matrimonial: acusación | 2016 | `impago-prestaciones-separacion-divorcio-nulidad-812` |
| 813 | Abandono de familia: acusación | 2016 | `abandono-familia-acusacion-813` |
| 831 | Maltrato habitual (violencia de género): acusación | 2016 | `maltrato-habitual-violencia-genero-acusacion-831` |
| 857 | Quebrantamiento de medida cautelar de alejamiento: acusación | 2016 | `quebrantamiento-medida-cautelar-alejamiento-acusacion-857` |

## Escritos de defensa (11)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 111 | Lesiones al animal de la pareja: escrito de defensa | 2023 | `lesiones-animal-pareja-escrito-defensa-111` |
| 284 | Tentativa de asesinato con agravantes de parentesco y de género: calificación de la defensa | 2021 | `tentativa-asesinato-agravantes-parentesco-genero-284` |
| 291 | Sustracción de menores: escrito de defensa | 2021 | `sustraccion-menores-escrito-defensa-291` |
| 483 | Inutilizar dispositivos electrónicos de control (violencia de género): defensa | 2019 | `inutilizar-dispositivos-electronicos-control-violencia-483` |
| 508 | Quebrantamiento de condena (prohibición de comunicación online): defensa | 2019 | `quebrantamiento-condena-prohibicion-comunicacion-online-508` |
| 805 | Matrimonio ilegal: defensa | 2016 | `matrimonio-ilegal-defensa-805` |
| 808 | Entrega de menor por precio para alterar la filiación: defensa | 2016 | `entrega-menor-precio-alterar-filiacion-defensa-808` |
| 810 | Abandono de familia: defensa | 2016 | `abandono-familia-defensa-810` |
| 811 | Impago de prestaciones por separación, divorcio o nulidad matrimonial: defensa | 2016 | `impago-prestaciones-separacion-divorcio-nulidad-811` |
| 834 | Maltrato habitual (violencia de género): defensa | 2016 | `maltrato-habitual-violencia-genero-defensa-834` |
| 856 | Quebrantamiento de medida cautelar de alejamiento: defensa | 2016 | `quebrantamiento-medida-cautelar-alejamiento-defensa-856` |
