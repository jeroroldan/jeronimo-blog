---
title: "Fechas y Horas en Front y Back: Masterclass Sin Bugs Temporales"
description: "UTC, timezone, offset, ISO 8601, guardado en backend, filtros de fecha y visualización en frontend, con el caso real del filtro 29/11 al 01/12 que mostraba el 27/11."
pubDate: "2026-12-02"
type: "masterclass"
level: "intermedio"
category: "desarrollo"
tags: ["fechas", "timezone", "utc", "backend", "frontend", "iso8601", "bug-real"]
readingTime: 22
language: "es"
---

# ⏰ Fechas y Horas en Front y Back Sin Sufrir

> Vas a dominar fechas en aplicaciones reales: guardar bien en el back, pedir bien por API y mostrar bien en el front.

## 🗺️ Mapa de 3 FASES

*Cómo leerlo: empezás en FASE 1 con lo universal, pasás a FASE 2 con el back, y cerrás en FASE 3 con el front y el bug real.*

* FASE 1 ⏰ Fundamentos: instante, calendario, UTC, timestamp e ISO.
* FASE 2 💾 Back: guardar, contrato de API y filtros por rango.
* FASE 3 🖥️ Front: picker, normalizar día y mostrar en local.

Niveles 1 → 5: PARTE 1 es Nivel 1, PARTE 2 es Nivel 2, PARTE 3 es Nivel 3, PARTE 4 es Nivel 4, y la práctica mixta final es Nivel 5.

## 📦 Pre-entrenamiento: 7 términos antes de empezar

*Cómo leerlo: tabla corta de nombre más idea de una línea, sin definiciones largas todavía.*

| Término | Idea en 1 línea |
|---------|-----------------|
| ⏰ Instante | Analogía: es como una foto con hora exacta del universo. |
| 📅 Fecha calendario | Analogía: es como un cumpleaños, importa el día, no la hora. |
| 🌍 UTC | Analogía: es como el meridiano cero de los relojes. |
| 🔢 Timestamp | Analogía: es como el número de serie de cada segundo. |

*Continúa la tabla (2/2).*

| Término | Idea en 1 línea |
|---------|-----------------|
| 🧭 Offset | Analogía: es como decir estoy a 3 horas de UTC. |
| 🗺️ Timezone | Analogía: es como la ciudad con sus reglas de horario. |
| 📏 Normalizar | Analogía: es como llevar todo al inicio o al fin del día. |

---

## 🧩 PARTE 1: Instante, Calendario, UTC e ISO (Nivel 1/5)

1. ❓ PRETEST — Si guardás un cumpleaños como momento con hora, ¿puede cambiar de día al mostrarlo en otro país?
   > Respuesta esperada: sí, porque al convertir la hora a otra zona el día puede moverse.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 POR QUÉ + LOGRO — Importa porque muchos bugs de fecha nacen de mezclar cumpleaños con momentos exactos. Vas a lograr separar ambos para siempre.

3. ⚡ VICTORIA RÁPIDA (<5 min) — Decí en voz alta ante cualquier fecha nueva: ¿esto es un instante o un cumpleaños? Clasificá cumpleaños de un amigo como calendario y hora de un pago como instante. Ya ganaste claridad.

4. 💡 CONCEPTO — Analogía: el instante es como una foto del universo, el calendario es como una fiesta que se repite cada año. Definición: instante es un punto exacto en el tiempo universal y se guarda en UTC; fecha calendario es un día humano sin hora atada y se guarda como día suelto.

5. 👀 EJEMPLO RESUELTO — Caso con números concretos: pago el 29 de noviembre a las 12:00 del mediodía en Argentina.
   * I Do: yo convierto ese mediodía local a referencia universal, que da 29 de noviembre a las 15:00 en UTC.
   * We Do: juntos verificamos que el número de serie de ese segundo es idéntico en Argentina y en Japón.
   * You Do: vos repetís la idea con un pago a las 18:00 y confirmás que también se mueve 3 horas hacia UTC.
   * Visual: Guardar en UTC → Enviar en ISO → Mostrar en local.
   * *Cómo leerlo: de izquierda a derecha, siempre en ese orden.*

6. ⚠️ CONTRA-EJEMPLO / ERROR TÍPICO — Guardar el cumpleaños 20 de mayo con hora incluida hace que en otro país aparezca como 19 de mayo. Corrección: para cumpleaños guardá solo día, mes y año, sin hora ni zona.

7. 🧪 PRÁCTICA — Clasificá estos 3 en instante o calendario: hora de una recolección, cumpleaños de un recolector, vencimiento de una ruta que es solo día.
   > Respuesta esperada: recolección es instante, cumpleaños es calendario, vencimiento por día es calendario.

8. 🔁 RECALL — Sin mirar: ¿qué se guarda en UTC y qué se guarda como día suelto? (Nivel Bloom: comprender.)
   > Respuesta esperada: instantes en UTC, calendarios como día suelto.

9. 📌 IDEA CLAVE — ⏰ El instante se guarda universal, el cumpleaños se guarda local.

10. ✅ AUTO-CHEQUEO + SIGUIENTE — [ ] Distingo instante de calendario. [ ] Sé qué es UTC. [ ] Sé qué es ISO como texto de viaje. Siguiente: PARTE 2 con zonas y horarios de verano.

---

## 🧭 PARTE 2: Timezone, Offset y Horario de Verano (Nivel 2/5)

1. ❓ PRETEST — Si una ciudad adelanta su reloj en verano, ¿alcanza con guardar menos 3 horas para siempre?
   > Respuesta esperada: no, porque ese menos 3 puede cambiar a menos 2 parte del año.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 POR QUÉ + LOGRO — Importa porque guardar solo el número te rompe la mitad del año en países con verano. Vas a lograr usar ciudad con reglas en vez de número fijo.

3. ⚡ VICTORIA RÁPIDA (<5 min) — Buscá en tu compu tu zona actual y anotá ciudad más número de hoy. Ejemplo: ciudad Buenos Aires, hoy menos 3. Ya ves las dos cosas separadas.

4. 💡 CONCEPTO — Analogía: el offset es como la distancia de hoy al centro, la timezone es como la ciudad con su historia de cambios. Definición: offset es la diferencia numérica con UTC en un momento dado; timezone es la región con reglas que dice cuándo cambia ese número.

5. 👀 EJEMPLO RESUELTO — Caso con números concretos: misma ciudad, invierno menos 5, verano menos 4.
   * I Do: yo muestro que Nueva York en enero marca menos 5 y en julio marca menos 4.
   * We Do: juntos vemos que si guardaste solo menos 5, en julio llegás una hora tarde.
   * You Do: vos explicás por qué conviene guardar ciudad Nueva York y calcular el número según la fecha.
   * Visual: Ciudad → Fecha → Número correcto.
   * *Cómo leerlo: la ciudad más la fecha te dan el número de ese día.*

6. ⚠️ CONTRA-EJEMPLO / ERROR TÍPICO — Guardar texto de fecha sin letra final ni número, como 2024-03-15 15:00, deja el momento ambiguo y cada navegador lo lee distinto. Corrección: viajá siempre con texto completo con zona o con marca de universal.

7. 🧪 PRÁCTICA — Decí qué guardarías: vuelo que sale a las 10:00 de Madrid en julio, turno que es todos los lunes sin hora, registro de sensor con segundo exacto.
   > Respuesta esperada: vuelo como instante con ciudad Madrid, lunes como calendario semanal, sensor como instante en UTC.

8. 🔁 RECALL — Sin mirar: ¿por qué la ciudad es más segura que el número solo? (Nivel Bloom: comprender.) Ya reaparece UTC de la PARTE 1.
   > Respuesta esperada: porque la ciudad conoce los cambios de verano y el número solo queda fijo y se vuelve falso.

9. 📌 IDEA CLAVE — 🗺️ Guarda la ciudad, calcula el número según la fecha.

10. ✅ AUTO-CHEQUEO + SIGUIENTE — [ ] Distingo offset de timezone. [ ] Sé qué rompe el horario de verano. [ ] Evito fechas ambiguas sin zona. Siguiente: PARTE 3 con back y filtros.

---

## 💾 PARTE 3: Back Que Guarda Bien y Filtra Bien (Nivel 3/5)

1. ❓ PRETEST — Pedís del 29 de noviembre al 1 de diciembre y el back devuelve también el 27 de noviembre con 4097 filas, ¿dónde mirarías primero?
   > Respuesta esperada: en los nombres de los filtros que envía el front y en si el back los ignora.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 POR QUÉ + LOGRO — Importa porque este fue el bug real: rango pedido 29/11 al 01/12 y tabla con 27/11. Vas a lograr pedir rangos que el back sí entiende.

3. ⚡ VICTORIA RÁPIDA (<5 min) — Abrí la pestaña de red de tu navegador, filtrá por colecciones, y mirá si viajan los 4 nombres de fecha. Si ves solo 2, ya encontraste al sospechoso.

4. 💡 CONCEPTO — Analogía: el contrato de API es como el idioma del mostrador, si pedís en otro idioma te traen todo el menú. Definición: el back espera nombres exactos de filtros y un inicio a las 00:00 más un fin a las 23:59 para incluir días completos.

5. 👀 EJEMPLO RESUELTO — Caso real con números: filtro visible 29/11/2026 al 01/12/2026.
   * I Do: yo muestro que el pedido correcto es desde 29/11 a las 00:00:00 hasta 01/12 a las 23:59:59.
   * We Do: juntos vemos que mandar el fin a las 00:00 del 01/12 esconde casi todo ese último día.
   * You Do: vos repetís con rango 29/11 al 29/11 y confirmás que debe ir de 00:00 a 23:59 del mismo día.
   * Visual: Elegir rango → Normalizar a día completo → Enviar 4 nombres.
   * *Cómo leerlo: primero elegís, luego expandís al día completo, luego enviás.*

6. ⚠️ CONTRA-EJEMPLO / ERROR TÍPICO — Error doble del caso real: mandar fin a las 00:00 recorta el último día, y mandar nombres que el back no espera hace que el back ignore el filtro y devuelva todo. Corrección: normalizar horas y enviar tanto el par clásico como el par que usa el resto del sistema.

7. 🧪 PRÁCTICA — Si el resto del sistema usa fecha-desde y fecha-hasta y tu módulo manda inicio y fin, ¿qué harías sin romper lo viejo?
   > Respuesta esperada: enviar los 4 nombres con el mismo valor normalizado para cubrir ambas convenciones. Ya reaparece normalizar de la PARTE 2.

8. 🔁 RECALL — Sin mirar: ¿por qué 27/11 podía aparecer si pediste desde 29/11? (Nivel Bloom: analizar.)
   > Respuesta esperada: porque el filtro fue ignorado por nombre incorrecto o recortado por hora, entonces llegaron filas fuera de rango.

9. 📌 IDEA CLAVE — 💾 Normalizá el día completo y hablá el idioma de filtros del back.

10. ✅ AUTO-CHEQUEO + SIGUIENTE — [ ] Normalizo inicio y fin del día. [ ] Verifico nombres de filtros en red. [ ] Entiendo inclusivo de día completo. Siguiente: PARTE 4 con front y defensa final.

---

## 🖥️ PARTE 4: Front Que Muestra Bien y Se Defiende (Nivel 4/5)

1. ❓ PRETEST — El selector muestra 29/11 al 01/12 pero la tabla trae 27/11, ¿es seguro culpar solo al back?
   > Respuesta esperada: no, el front también debe normalizar y filtrar en cliente como defensa.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 POR QUÉ + LOGRO — Importa porque el picker te da medianoche y el viaje a universal te mueve 3 horas. Vas a lograr que lo visible y lo pedido siempre coincidan.

3. ⚡ VICTORIA RÁPIDA (<5 min) — Elegí hoy en el selector y comprobá que tu estado interno guarda hoy a las 00:00 y hoy a las 23:59, no dos medianoches iguales. Ya ves la normalización.

4. 💡 CONCEPTO — Analogía: el picker es como un sello que solo marca el día, vos debés pintar todo el día de 00:00 a 23:59. Definición: normalizar es forzar inicio del día y fin del día antes de pedir, y mostrar en local es convertir lo universal solo al pintar.

5. 👀 EJEMPLO RESUELTO — Caso con números: elegís 29/11 en calendario argentino.
   * I Do: yo muestro que el picker da 29/11 a las 00:00 local.
   * We Do: juntos vemos que al viajar se vuelve 29/11 a las 03:00 universal por el menos 3.
   * You Do: vos confirmás que el fin del 01/12 debe viajar como 01/12 a las 23:59 local para no perder ese día.
   * Visual: Elegir día → Pintar día completo → Mostrar en local.
   * *Cómo leerlo: el día elegido se expande y solo al final se muestra bonito.*

6. ⚠️ CONTRA-EJEMPLO / ERROR TÍPICO — Esperar 300 milisegundos sin controlar duplicados dispara dos pedidos iguales, y si el rango es inválido y volvés al rango viejo, el error viejo queda pegado. Corrección: ignorar duplicados exactos y limpiar el error cuando volvés al rango bueno.

7. 🧪 PRÁCTICA MIXTA (Nivel 5/5) — Mezcla de las 3 FASES con contexto nuevo: tenés recolección del 27/11 a las 12:00, filtro 29/11 al 01/12, y back que ignora filtros.
   * A: ¿es instante o calendario esa recolección? ¿Y el filtro?
   * B: si el back ignora el filtro, ¿qué defensa del front evita mostrar el 27/11?
   * C: ¿qué 4 nombres de fecha mandarías y con qué horas?
   > Respuesta esperada: A: ambos son instantes con rango. B: filtro en cliente por fecha entre inicio y fin. C: inicio y fin más fecha-desde y fecha-hasta, de 00:00 a 23:59. Ya reaparecen UTC, timezone y normalizar.

8. 🔁 RECALL — Sin mirar: ¿cuáles son las 3 defensas del front ante un back que ignora fechas? (Nivel Bloom: evaluar.)
   > Respuesta esperada: normalizar día completo, evitar pedidos duplicados y filtrar en cliente por rango.

9. 📌 IDEA CLAVE — 🖥️ Lo que se ve, se pide y se filtra en el mismo rango.

10. ✅ AUTO-CHEQUEO + SIGUIENTE — [ ] Normalizo antes de pedir. [ ] Filtro en cliente por rango. [ ] Verifico red ante cada cambio de fecha. Siguiente: repasá el glosario y aplicá el checklist en tu módulo real.

---

## 📚 Glosario (exceptuado del límite de 4 filas, declarado aquí)

*Cómo leerlo: tablas cortas de 4 filas, término más definición de una línea.*

| Término | Definición de 1 línea |
|---------|----------------------|
| ⏰ Instante | Punto exacto en el tiempo universal, se guarda en UTC. |
| 📅 Fecha calendario | Día humano sin hora atada, se guarda como día suelto. |
| 🌍 UTC | Referencia cero sin verano, base para guardar momentos. |
| 🔢 Timestamp | Número de segundos desde 1970, idéntico en todo el mundo. |

*Continúa la tabla (2/4).*

| Término | Definición de 1 línea |
|---------|----------------------|
| 📄 ISO 8601 | Texto estándar de viaje para fechas con hora y zona. |
| 🧭 Offset | Diferencia numérica con UTC válida solo en ese momento. |
| 🗺️ Timezone IANA | Ciudad con reglas que dice cuándo cambia el offset. |
| ☀️ DST | Horario de verano que mueve el reloj y cambia el offset. |

*Continúa la tabla (3/4).*

| Término | Definición de 1 línea |
|---------|----------------------|
| 📏 Normalizar | Llevar inicio a 00:00 y fin a 23:59 del día. |
| 📦 StartOfDay | Inicio del día a las 00:00:00 para no perder la mañana. |
| 🏁 EndOfDay | Fin del día a las 23:59:59 para incluir todo el día. |
| 📡 Contrato API | Nombres exactos de filtros que el back sí entiende. |

*Continúa la tabla (4/4).*

| Término | Definición de 1 línea |
|---------|----------------------|
| 🔍 DateFrom DateTo | Par de filtros usado por casi todo el sistema. |
| ↔️ Start End | Par clásico del módulo que se mantiene por compatibilidad. |
| 🛡️ Filtro cliente | Segunda defensa que oculta filas fuera del rango. |
| ✅ Rango inclusivo | Rango que incluye ambos extremos con día completo. |
