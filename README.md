# Violencia de género, órdenes de protección e impago de pensiones (parte 2 de 3) · España

> Plugin `modelos-violencia-de-genero-espana-parte-2` · **22 formularios** · parte 2 de 3 · requiere Jurisprudenciator

## Para qué sirve

Violencia de género y delitos en la familia: 22 formularios revisados el 17-11-2026, cada uno convertido en una skill que lo rellena paso a paso (Sección de Violencia sobre la Mujer, orden de protección, quebrantamiento, maltrato habitual, abandono de familia, impago de pensiones, sustracción de menores). Parte 2 de 3: escritos de acusación, escritos de defensa. Requiere Jurisprudenciator conectado: sin él las skills no redactan ni verifican nada.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el escrito en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

Esta parte trae:

- **Escritos de acusación** (11)
- **Escritos de defensa** (11)

## Las 3 partes de este plugin

«Violencia de género, órdenes de protección e impago de pensiones · España» se ha dividido en 3 plugins para que cada uno cumpla el tamaño máximo del directorio de Claude. Instala la parte que necesites o todas:

- Parte 1: [`modelos-violencia-de-genero-espana`](https://github.com/DerechoVirtual/modelos-juridicos-penal-espana/tree/main/plugins/modelos-violencia-de-genero-espana) · Conformidad, Recursos e impugnaciones, Querellas y denuncias
- **Parte 2: [`modelos-violencia-de-genero-espana-parte-2`](https://github.com/DerechoVirtual/modelos-violencia-de-genero-espana-parte-2)** · Escritos de acusación, Escritos de defensa
- Parte 3: [`modelos-violencia-de-genero-espana-parte-3`](https://github.com/DerechoVirtual/modelos-violencia-de-genero-espana-parte-3) · Medidas cautelares y protección, Resoluciones, actas y documentos, Solicitudes y escritos de trámite

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del escrito (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el escrito con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/modelos-violencia-de-genero-espana-parte-2:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de presentarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/modelos-violencia-de-genero-espana-parte-2
/plugin install modelos-violencia-de-genero-espana-parte-2@modelos-violencia-de-genero-espana-parte-2
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/modelos-violencia-de-genero-espana-parte-2`.

## Formularios

La lista completa de esta parte, con el número y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/modelos-violencia-de-genero-espana-parte-2:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
