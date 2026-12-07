# Análisis de zonas grises — CA #5

**Criterio de aceptación:** El usuario puede agregar una nueva tarjeta como método de pago.

**Funcionalidad:** Agregar tarjeta como método de pago — Urban Routes
**Fuentes:** CA #5 + capturas del modal "Agregar tarjeta"
**Autor del análisis:** Will
**Fecha:** 2026-08-31

---

## Hallazgos

| # | Requisito / Detalle | Fuente | Estatus | Notes |
|---|---|---|---|---|
| 3 | El título del modal dice "Agregar tarjeta", no "agregar una nueva tarjeta" como indica el CA | Ambos | ⚠️ Gap encontrado | El CA habla de agregar una tarjeta *nueva*, lo que da a entender que ya hay una tarjeta agregada previamente. El texto del diseño no refleja esa diferencia. Necesita aclararse cuál es el escenario real de partida. |
| 4 | No se solicita el nombre del titular de la tarjeta | Diseño | ⚠️ Gap encontrado | El formulario no incluye campo para el nombre del titular. Necesita aclararse si es un dato requerido en el registro de la tarjeta. |
| 5 | Texto "(no la tuya)" en la etiqueta del número de tarjeta | Diseño | ⚠️ Gap encontrado | La información que entrega ese texto no es clara. Necesita aclararse qué significa y si corresponde que aparezca en la interfaz. |
| 6 | Longitud esperada del número de tarjeta y del código | Diseño | ⚠️ Gap encontrado | La casilla del número de tarjeta hace referencia a una tarjeta de 12 dígitos, cuando en la realidad son de 16. Lo mismo ocurre con la casilla de código, que normalmente es de 3 dígitos. Necesita aclararse el formato correcto de ambos campos. |
| 7 | Fecha de vencimiento / válido hasta | Diseño | ⚠️ Gap encontrado | No se especifica la fecha de vencimiento o "válido hasta", que es un dato que siempre se solicita en los registros de tarjetas. Necesita aclararse si el campo existe y cómo debe capturarse. |

---

## Resumen

- Total de puntos revisados: 5
- ✅ Claro: 0
- ⚠️ Gap encontrado: 5

Los cinco puntos fueron planteados como hallazgos, por lo que ninguno quedó marcado como Claro.
