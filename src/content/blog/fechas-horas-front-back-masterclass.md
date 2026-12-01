---
title: "Fechas y Horas en Front y Back: Masterclass Sin Bugs Temporales"
description: "UTC, timezone, offset, ISO 8601, guardado en backend, filtros de fecha y visualización en frontend, con el caso real del filtro 29/11 al 01/12 que mostraba el 27/11."
pubDate: "2026-12-02"
type: "masterclass"
level: "intermedio"
category: "desarrollo"
tags: ["fechas", "timezone", "utc", "backend", "frontend", "iso8601", "bug-real"]
readingTime: 38
language: "es"
---

# ⏰ Fechas y Horas en Front y Back Sin Sufrir

> Vas a dominar fechas en aplicaciones reales: guardar bien en el back, pedir bien por API y mostrar bien en el front.

## 🗺️ Mapa de 3 FASES

*Cómo leerlo: empezás en FASE 1 con lo universal, pasás a FASE 2 con el back, y cerrás en FASE 3 con el front y el bug real.*

* **FASE 1 🧱** Cimientos y fundamentos: qué es el tiempo, calendario, instante, UTC e ISO.
* **FASE 2 💾** Back: guardar, contrato de API y filtros por rango.
* **FASE 3 🖥️** Front: picker, normalizar día y mostrar en local.

Niveles 1 → 5: PARTE 1 cimientos es Nivel 1, PARTE 2 instantes es Nivel 2, PARTE 3 zonas es Nivel 3, PARTE 4 back es Nivel 4, PARTE 5 front con práctica mixta es Nivel 5.

## 📦 Pre-entrenamiento: 7 términos antes de empezar

*Cómo leerlo: tabla corta de nombre más idea de una línea, sin definiciones largas todavía.*

| Término | Idea en 1 línea |
|---------|-----------------|
| ⏰ Instante | Es como una foto con hora exacta del universo. |
| 📅 Fecha calendario | Es como un cumpleaños, importa el día, no la hora. |
| 🌍 UTC | Es como el meridiano cero de los relojes. |
| 🔢 Timestamp | Es como el número de serie de cada segundo. |

*Continúa la tabla (2/2).*

| Término | Idea en 1 línea |
|---------|-----------------|
| 🧭 Offset | Es como decir estoy a 3 horas de UTC. |
| 🗺️ Timezone | Es como la ciudad con sus reglas de horario. |
| 📏 Normalizar | Es como llevar todo al inicio o al fin del día. |

---

## 🧱 PARTE 1: Cimientos del Tiempo (Nivel 1/5)

1. ❓ **PRETEST** — Si sumás 1 día al 28 de febrero de 2024, ¿caés en 29 de febrero o en 1 de marzo?
   > Respuesta esperada: caés en 29 de febrero, porque 2024 es bisiesto.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 **POR QUÉ + LOGRO** — Importa porque sin estos cimientos todo lo demás parece magia. Vas a lograr leer cualquier fecha como una cuenta simple.

3. ⚡ **VICTORIA RÁPIDA** (<5 min) — Dibujá en un papel una recta con 3 marcas: ayer, hoy, mañana. Escribí debajo la fecha de cada marca. Ya tenés una línea de tiempo.

4. 💡 **CONCEPTO** — Analogía: el tiempo es como una cinta métrica infinita donde cada segundo es un centímetro. Definición: segundo, minuto, hora y día son bloques que se agrupan; el calendario gregoriano es la regla que dice cuántos días trae cada mes; el año bisiesto agrega un día cada 4 años salvo excepciones de siglo.

5. 👀 **EJEMPLO RESUELTO** — Caso con números concretos: sumar días cruzando fin de mes.
   * **I Do**: Yo sumo 1 día al 28/02/2024 y llego al 29/02/2024 porque 2024 es bisiesto.
   * **We Do**: Juntos sumamos 1 día al 28/02/2025 y llegamos al 01/03/2025 porque 2025 no es bisiesto.
   * **You Do**: Vos sumás 5 días al 27/11/2026 y confirmás que llegás al 02/12/2026 cruzando de mes.
   * Visual: Ubicar en la recta → Sumar bloques → Leer el nuevo día.
   * *Cómo leerlo: primero te parás en la fecha, luego avanzás, luego leés.*
   * ➕ **Segundo caso**: El día no siempre dura 24 horas. El día que entra el horario de verano dura 23 horas y el día que sale dura 25 horas. Por eso sumar 24 horas no siempre es sumar 1 día de calendario.
   * ➕ **Tercer caso**: Restar cruza para atrás. Si al 01/12/2026 le restás 4 días llegás al 27/11/2026. Este es el salto del bug real, y por eso hay que comparar instantes con horas incluidas y no solo nombres de día.

6. ⚠️ **CONTRA-EJEMPLO / ERROR TÍPICO** — Pensar que febrero siempre trae 28 días te rompe las cuentas de vencimientos. Corrección: preguntá siempre si el año es bisiesto antes de asumir el día siguiente.
   * ➕ **Otro error**: Pensar que 1 día es siempre 24 horas exactas. En cambio de horario de verano esa cuenta te deja una hora corridos. Corrección: para calendario sumá días de calendario, para instantes compará segundos universales.

7. 🧪 **PRÁCTICA** — Resolvé: 28/02/2024 más 2 días, 28/02/2025 más 2 días, 01/01/2026 menos 1 día.
   > Respuesta esperada: 28/02/2024 más 2 días es 01/03/2024, 28/02/2025 más 2 días es 02/03/2025, 01/01/2026 menos 1 día es 31/12/2025.

8. 🔁 **RECALL** — Sin mirar: ¿qué es un bisiesto y por qué cambia las sumas? (Nivel Bloom: comprender.)
   > Respuesta esperada: es un año con 29 de febrero que agrega un día y mueve todas las sumas que cruzan febrero.

9. 📌 **IDEA CLAVE** — 🧱 El tiempo es una recta y el calendario es su regla con excepciones.

10. ✅ **AUTO-CHEQUEO + SIGUIENTE** — [ ] Sumo días cruzando meses. [ ] Sé qué es bisiesto. [ ] Distingo día de 24 horas de día de calendario. Siguiente: PARTE 2 con instantes y calendarios.

---

## ⏰ PARTE 2: Instante, Calendario, UTC e ISO (Nivel 2/5)

1. ❓ **PRETEST** — Si guardás un cumpleaños como momento con hora, ¿puede cambiar de día al mostrarlo en otro país?
   > Respuesta esperada: sí, porque al convertir la hora a otra zona el día puede moverse.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 **POR QUÉ + LOGRO** — Importa porque muchos bugs de fecha nacen de mezclar cumpleaños con momentos exactos. Vas a lograr separar ambos para siempre.

3. ⚡ **VICTORIA RÁPIDA** (<5 min) — Decí en voz alta ante cualquier fecha nueva: ¿esto es un instante o un cumpleaños? Clasificá cumpleaños de un amigo como calendario y hora de un pago como instante. Ya ganaste claridad.

4. 💡 **CONCEPTO** — Analogía: el instante es como una foto del universo, el calendario es como una fiesta que se repite cada año. Definición: instante es un punto exacto en el tiempo universal y se guarda en UTC; fecha calendario es un día humano sin hora atada y se guarda como día suelto.

5. 👀 **EJEMPLO RESUELTO** — Caso con números concretos: pago el 29 de noviembre a las 12:00 del mediodía en Argentina.
   * **I Do**: Yo convierto ese mediodía local a referencia universal, que da 29 de noviembre a las 15:00 en UTC.
   * **We Do**: Juntos verificamos que el número de serie de ese segundo es idéntico en Argentina y en Japón.
   * **You Do**: Vos repetís la idea con un pago a las 18:00 y confirmás que también se mueve 3 horas hacia UTC.
   * Visual: Guardar en UTC → Enviar en ISO → Mostrar en local.
   * *Cómo leerlo: de izquierda a derecha, siempre en ese orden.*
   * ➕ **Segundo caso**: Turno de noche que cruza medianoche. Entrada 29/11 a las 22:00 y salida 30/11 a las 06:00 en Argentina. En universal son 30/11 a las 01:00 y 30/11 a las 09:00. El día cambia al viajar, pero el instante es el mismo.
   * ➕ **Tercer caso**: Año Nuevo. Cuando en Buenos Aires son las 21:00 del 31/12, en Madrid ya es 01:00 del 01/01. Mismo instante universal, distinto día en el calendario local.

6. ⚠️ **CONTRA-EJEMPLO / ERROR TÍPICO** — Guardar el cumpleaños 20 de mayo con hora incluida hace que en otro país aparezca como 19 de mayo. Corrección: para cumpleaños guardá solo día, mes y año, sin hora ni zona.
   * ➕ **Otro error**: Guardar la hora de un pago como texto 29/11 12:00 sin decir de qué ciudad. Al leerlo desde España se interpreta como 12:00 de España y el pago se mueve 4 horas. Corrección: guardá el instante en UTC más la ciudad de origen.

7. 🧪 **PRÁCTICA** — Clasificá estos 3 en instante o calendario: hora de una recolección, cumpleaños de un recolector, vencimiento de una ruta que es solo día. Luego clasificá estos 3 más: alarma del sensor a las 12:04:33 exactas, feriado nacional 25/12, horario semanal lunes a viernes de 09:00 a 18:00.
   > Respuesta esperada: Primera tanda: recolección es instante, cumpleaños es calendario, vencimiento por día es calendario. Segunda tanda: alarma del sensor es instante, feriado es calendario, horario semanal es calendario con hora repetida, no instante único.

8. 🔁 **RECALL** — Sin mirar: ¿qué se guarda en UTC y qué se guarda como día suelto? (Nivel Bloom: comprender.)
   > Respuesta esperada: instantes en UTC, calendarios como día suelto.

9. 📌 **IDEA CLAVE** — ⏰ El instante se guarda universal, el cumpleaños se guarda local.

10. ✅ **AUTO-CHEQUEO + SIGUIENTE** — [ ] Distingo instante de calendario. [ ] Sé qué es UTC. [ ] Sé qué es ISO como texto de viaje. Siguiente: PARTE 3 con zonas y horarios de verano.

---

## 🧭 PARTE 3: Timezone, Offset y Horario de Verano (Nivel 3/5)

1. ❓ **PRETEST** — Si una ciudad adelanta su reloj en verano, ¿alcanza con guardar menos 3 horas para siempre?
   > Respuesta esperada: no, porque ese menos 3 puede cambiar a menos 2 parte del año.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 **POR QUÉ + LOGRO** — Importa porque guardar solo el número te rompe la mitad del año en países con verano. Vas a lograr usar ciudad con reglas en vez de número fijo.

3. ⚡ **VICTORIA RÁPIDA** (<5 min) — Buscá en tu compu tu zona actual y anotá ciudad más número de hoy. Ejemplo: ciudad Buenos Aires, hoy menos 3. Ya ves las dos cosas separadas.

4. 💡 **CONCEPTO** — Analogía: el offset es como la distancia de hoy al centro, la timezone es como la ciudad con su historia de cambios. Definición: offset es la diferencia numérica con UTC en un momento dado; timezone es la región con reglas que dice cuándo cambia ese número.

5. 👀 **EJEMPLO RESUELTO** — Caso con números concretos: misma ciudad, invierno menos 5, verano menos 4.
   * **I Do**: Yo muestro que Nueva York en enero marca menos 5 y en julio marca menos 4.
   * **We Do**: Juntos vemos que si guardaste solo menos 5, en julio llegás una hora tarde.
   * **You Do**: Vos explicás por qué conviene guardar ciudad Nueva York y calcular el número según la fecha.
   * Visual: Ciudad → Fecha → Número correcto.
   * *Cómo leerlo: la ciudad más la fecha te dan el número de ese día.*
   * ➕ **Segundo caso**: Reunión el 15/03 a las 14:30 en Buenos Aires vista desde Tokio. En Buenos Aires son las 14:30 del 15/03, en Tokio son las 02:30 del 16/03. Mismo instante, distinto día y hora local.
   * ➕ **Tercer caso**: Vuelo Madrid a Buenos Aires que sale 01/07 a las 10:00 de Madrid y llega 01/07 a las 16:00 de Buenos Aires. Parecen 6 horas, pero en universal son 08:00 a 19:00, o sea 11 horas de vuelo. Sin ciudad te engaña la resta directa.

6. ⚠️ **CONTRA-EJEMPLO / ERROR TÍPICO** — Guardar texto de fecha sin letra final ni número, como 2024-03-15 15:00, deja el momento ambiguo y cada navegador lo lee distinto. Corrección: viajá siempre con texto completo con zona o con marca de universal.
   * ➕ **Otro error**: Asumir que Chile y Argentina siempre van juntos porque hoy ambos marcan menos 3. Chile cambia en verano y Argentina no, entonces en abril se separan una hora. Corrección: nunca copies el número del vecino, usá la ciudad de cada evento.

7. 🧪 **PRÁCTICA** — Decí qué guardarías: vuelo que sale a las 10:00 de Madrid en julio, turno que es todos los lunes sin hora, registro de sensor con segundo exacto. Luego sumá: llamada entre Madrid y Buenos Aires en julio y en enero, ¿cambia la diferencia?
   > Respuesta esperada: Vuelo como instante con ciudad Madrid, lunes como calendario semanal, sensor como instante en UTC. Segunda parte: sí, en julio Madrid está en horario de verano y la diferencia con Buenos Aires es de 5 horas, en enero es de 4 horas.

8. 🔁 **RECALL** — Sin mirar: ¿por qué la ciudad es más segura que el número solo? (Nivel Bloom: comprender.) Ya reaparece UTC de la PARTE 2.
   > Respuesta esperada: Porque la ciudad conoce los cambios de verano y el número solo queda fijo y se vuelve falso.

9. 📌 **IDEA CLAVE** — 🗺️ Guarda la ciudad, calcula el número según la fecha.

10. ✅ **AUTO-CHEQUEO + SIGUIENTE** — [ ] Distingo offset de timezone. [ ] Sé qué rompe el horario de verano. [ ] Evito fechas ambiguas sin zona. Siguiente: PARTE 4 con back y filtros.

---

## 💾 PARTE 4: Back Que Guarda Bien y Filtra Bien (Nivel 4/5)

1. ❓ **PRETEST** — Pedís del 29 de noviembre al 1 de diciembre y el back devuelve también el 27 de noviembre con 4097 filas, ¿donde mirarías primero?
   > Respuesta esperada: en los nombres de los filtros que envía el front y en si el back los ignora.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 **POR QUÉ + LOGRO** — Importa porque este fue el bug real: rango pedido 29/11 al 01/12 y tabla con 27/11. Vas a lograr pedir rangos que el back sí entiende.

3. ⚡ **VICTORIA RÁPIDA** (<5 min) — Abrí la pestaña de red de tu navegador, filtrá por colecciones, y mirá si viajan los 4 nombres de fecha. Si ves solo 2, ya encontraste al sospechoso.

4. 💡 **CONCEPTO** — Analogía: el contrato de API es como el idioma del mostrador, si pedís en otro idioma te traen todo el menú. Definición: el back espera nombres exactos de filtros y un inicio a las 00:00 más un fin a las 23:59 para incluir días completos.

5. 👀 **EJEMPLO RESUELTO** — Caso real con números: filtro visible 29/11/2026 al 01/12/2026.
   * **I Do**: Yo muestro que el pedido correcto es desde 29/11 a las 00:00:00 hasta 01/12 a las 23:59:59.
   * **We Do**: Juntos vemos que mandar el fin a las 00:00 del 01/12 esconde casi todo ese último día.
   * **You Do**: Vos repetís con rango 29/11 al 29/11 y confirmás que debe ir de 00:00 a 23:59 del mismo día.
   * Visual: Elegir rango → Normalizar a día completo → Enviar 4 nombres.
   * *Cómo leerlo: primero elegís, luego expandís al día completo, luego enviás.*
   * ➕ **Segundo caso**: Mismo filtro pero el back ignora los nombres. Pedís 29/11 al 01/12 y el back devuelve 4097 filas desde el 27/11. Ahí descubrís que viajaban solo 2 nombres y el resto del sistema usa otros 2. La corrección es enviar los 4 nombres con el mismo valor.
   * ➕ **Tercer caso**: Paginación con filtro. Pedís página 1 con 25 filas del 29/11 al 01/12 y el total dice 4097 en vez de unas 300. Eso confirma que el total es sin filtrar. La corrección es verificar el total después de normalizar, no solo la primera página.

6. ⚠️ **CONTRA-EJEMPLO / ERROR TÍPICO** — Error doble del caso real: mandar fin a las 00:00 recorta el último día, y mandar nombres que el back no espera hace que el back ignore el filtro y devuelva todo. Corrección: normalizar horas y enviar tanto el par clásico como el par que usa el resto del sistema.
   * ➕ **Otro error**: Comparar fechas como texto letra por letra en vez de comparar instantes. El texto 01/12/2026 es menor que 27/11/2026 si lo comparás como letras por el 0 inicial. Corrección: compará siempre números de instante, nunca texto.
   * 🔧 **Cambio 1 aplicado: normalizar inicio y fin en el servicio.** *Cómo leerlo: qué cambia, qué ejemplo soluciona y para qué sirve.*

   | Aspecto | Detalle |
   |---------|---------|
   | 🔧 Qué cambia | El inicio se fuerza a 00:00:00 y el fin a 23:59:59 antes de viajar. |
   | 🧪 Ejemplo que soluciona | Fin 01/12 a las 00:00 escondía ese día; ahora viaja a las 23:59 y el 01/12 sí aparece. |
   | 🎯 Para qué sirve | Para incluir días completos y no perder ni la mañana ni la noche del rango. |

   * 🔧 **Cambio 2 aplicado: enviar los 4 nombres de fecha.** *Cómo leerlo: misma tabla de 3 filas, un cambio por vez.*

   | Aspecto | Detalle |
   |---------|---------|
   | 🔧 Qué cambia | Viajan inicio y fin más fecha-desde y fecha-hasta con el mismo valor. |
   | 🧪 Ejemplo que soluciona | Pedido 29/11 al 01/12 que volvía con 4097 filas desde el 27/11; ahora el back reconoce el filtro. |
   | 🎯 Para qué sirve | Para hablar ambos idiomas de filtros sin romper lo viejo. |

   * 🔧 **Cambio 3 aplicado: filtro en cliente por rango.** *Cómo leerlo: defensa final aunque el back falle.*

   | Aspecto | Detalle |
   |---------|---------|
   | 🔧 Qué cambia | La tabla oculta toda fila con fecha fuera del inicio y fin elegidos. |
   | 🧪 Ejemplo que soluciona | Aunque lleguen filas del 27/11, la tabla solo pinta las del 29/11 al 01/12. |
   | 🎯 Para qué sirve | Para que lo visible siempre respete lo pedido.

7. 🧪 **PRÁCTICA** — Si el resto del sistema usa fecha-desde y fecha-hasta y tu módulo manda inicio y fin, ¿qué harías sin romper lo viejo? Luego: pedís 29/11 al 01/12 y el total sigue en 4097, ¿qué 2 cosas mirás en la pestaña de red?
   > Respuesta esperada: Enviar los 4 nombres con el mismo valor normalizado para cubrir ambas convenciones. Ya reaparece normalizar de la PARTE 3. Segunda parte: mirá los nombres exactos de los filtros enviados y las horas de inicio y fin, buscando fin a las 00:00 o nombres ignorados.

8. 🔁 **RECALL** — Sin mirar: ¿por qué 27/11 podía aparecer si pediste desde 29/11? (Nivel Bloom: analizar.)
   > Respuesta esperada: Porque el filtro fue ignorado por nombre incorrecto o recortado por hora, entonces llegaron filas fuera de rango.

9. 📌 **IDEA CLAVE** — 💾 Normalizá el día completo y hablá el idioma de filtros del back.

10. ✅ **AUTO-CHEQUEO + SIGUIENTE** — [ ] Normalizo inicio y fin del día. [ ] Verifico nombres de filtros en red. [ ] Entiendo inclusivo de día completo. Siguiente: PARTE 5 con front y defensa final.

---

## 🖥️ PARTE 5: Front Que Muestra Bien y Se Defiende (Nivel 5/5)

1. ❓ **PRETEST** — El selector muestra 29/11 al 01/12 pero la tabla trae 27/11, ¿es seguro culpar solo al back?
   > Respuesta esperada: no, el front también debe normalizar y filtrar en cliente como defensa.
   > Si acertás: camino rápido → andá al punto 7.

2. 🎯 **POR QUÉ + LOGRO** — Importa porque el picker te da medianoche y el viaje a universal te mueve 3 horas. Vas a lograr que lo visible y lo pedido siempre coincidan.

3. ⚡ **VICTORIA RÁPIDA** (<5 min) — Elegí hoy en el selector y comprobá que tu estado interno guarda hoy a las 00:00 y hoy a las 23:59, no dos medianoches iguales. Ya ves la normalización.

4. 💡 **CONCEPTO** — Analogía: el picker es como un sello que solo marca el día, vos debés pintar todo el día de 00:00 a 23:59. Definición: normalizar es forzar inicio del día y fin del día antes de pedir, y mostrar en local es convertir lo universal solo al pintar.

5. 👀 **EJEMPLO RESUELTO** — Caso con números: elegís 29/11 en calendario argentino.
   * **I Do**: Yo muestro que el picker da 29/11 a las 00:00 local.
   * **We Do**: Juntos vemos que al viajar se vuelve 29/11 a las 03:00 universal por el menos 3.
   * **You Do**: Vos confirmás que el fin del 01/12 debe viajar como 01/12 a las 23:59 local para no perder ese día.
   * Visual: Elegir día → Pintar día completo → Mostrar en local.
   * *Cómo leerlo: el día elegido se expande y solo al final se muestra bonito.*
   * ➕ **Segundo caso**: Escribís el rango a mano como 29/11/2026 guion 1/12/2026 y el pedido no sale. El texto no es fecha válida hasta que el calendario lo convierte a día real. La corrección es elegir desde el calendario o validar el texto antes de pedir.
   * ➕ **Tercer caso**: Pasás de página 1 a página 2 con el mismo filtro y la tabla salta al 27/11. La página 2 se pidió sin reenviar el rango normalizado. La corrección es que cada cambio de página reenvíe el mismo rango guardado.

6. ⚠️ **CONTRA-EJEMPLO / ERROR TÍPICO** — Esperar 300 milisegundos sin controlar duplicados dispara dos pedidos iguales, y si el rango es inválido y volvés al rango viejo, el error viejo queda pegado. Corrección: ignorar duplicados exactos y limpiar el error cuando volvés al rango bueno.
   * ➕ **Otro error**: Mostrar la fecha universal cruda en la tabla en vez de convertir a local. El usuario ve 27/11 a las 03:00 universal y cree que es un dato viejo, cuando en local es 27/11 a las 00:00. Corrección: convertir a local solo al pintar, nunca al guardar.
   * 🔧 **Cambio 4 aplicado: escucha del selector con pausa y control de duplicados.** *Cómo leerlo: qué cambia, qué ejemplo soluciona y para qué sirve.*

   | Aspecto | Detalle |
   |---------|---------|
   | 🔧 Qué cambia | Espera breve, ignora fechas inválidas y no repite el mismo rango dos veces. |
   | 🧪 Ejemplo que soluciona | Elegir 29/11 y 01/12 seguidos ya no dispara 2 pedidos; volver al rango bueno limpia el error viejo. |
   | 🎯 Para qué sirve | Para pedir una sola vez y no dejar errores pegados. |

   * 🔧 **Cambio 5 aplicado: guardar rango normalizado y volver a página 1.** *Cómo leerlo: misma tabla de 3 filas.*

   | Aspecto | Detalle |
   |---------|---------|
   | 🔧 Qué cambia | Todo rango guardado queda en 00:00 a 23:59 y reinicia la paginación. |
   | 🧪 Ejemplo que soluciona | Pasar de página 2 a nuevo filtro ya no muestra el 27/11 de la página vieja. |
   | 🎯 Para qué sirve | Para que cada filtro arranque desde la primera página del nuevo rango. |

   * 🔧 **Cambio 6 aplicado: prueba automática del filtro de fecha.** *Cómo leerlo: última tabla de cambios.*

   | Aspecto | Detalle |
   |---------|---------|
   | 🔧 Qué cambia | La prueba monta el selector con adaptador de fecha y revisa los filtros viajados. |
   | 🧪 Ejemplo que soluciona | Si alguien rompe la normalización, la prueba ve que el inicio no es 00:00 o el fin no es 23:59 y falla. |
   | 🎯 Para qué sirve | Para blindar el bug real del 29/11 al 01/12 para siempre. |

7. 🧪 **PRÁCTICA MIXTA (Nivel 5/5)** — Mezcla de las 3 FASES con contexto nuevo: tenés recolección del 27/11 a las 12:00, filtro 29/11 al 01/12, y back que ignora filtros.
   * **A**: ¿es instante o calendario esa recolección? ¿Y el filtro?
   * **B**: Si el back ignora el filtro, ¿qué defensa del front evita mostrar el 27/11?
   * **C**: ¿Qué 4 nombres de fecha mandarías y con qué horas?
   * **D**: Pasás a página 2 y vuelve el 27/11, ¿qué olvidó reenviar el front?
   * **E**: El usuario escribe el rango a mano y no sale el pedido, ¿qué validás primero?
   > Respuesta esperada: A: ambos son instantes con rango. B: filtro en cliente por fecha entre inicio y fin. C: inicio y fin más fecha-desde y fecha-hasta, de 00:00 a 23:59. D: olvidó reenviar el rango normalizado en el cambio de página. E: que ambas fechas sean días válidos antes de pedir. Ya reaparecen UTC, timezone y normalizar.

8. 🔁 **RECALL** — Sin mirar: ¿cuáles son las 3 defensas del front ante un back que ignora fechas? (Nivel Bloom: evaluar.)
   > Respuesta esperada: normalizar día completo, evitar pedidos duplicados y filtrar en cliente por rango.

9. 📌 **IDEA CLAVE** — 🖥️ Lo que se ve, se pide y se filtra en el mismo rango.

10. ✅ **AUTO-CHEQUEO + SIGUIENTE** — [ ] Normalizo antes de pedir. [ ] Filtro en cliente por rango. [ ] Verifico red ante cada cambio de fecha. Siguiente: repasá el glosario y aplicá el checklist en tu módulo real.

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