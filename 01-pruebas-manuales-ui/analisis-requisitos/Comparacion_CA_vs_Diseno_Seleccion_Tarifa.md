# Comparación CA vs. Diseño — Selección de tipo de tarifa (Urban Routes)

**Fuentes:** 3 criterios de aceptación + mockup del selector de tarifas (tarjeta horizontal: Casual $2.45 resaltada, Camping $4, De lujo $10, cada una con icono de vehículo).

**Alcance:** solo hallazgos verificables contra una de las dos fuentes. Lo que no está evidenciado en ninguna se trasladó a preguntas.

**Fecha:** 2026-08-31

---

## Criterios de aceptación evaluados

- El usuario puede ver los tipos de tarifas disponibles
- El usuario puede seleccionar un tipo de tarifa
- La tarifa seleccionada queda resaltada

---

## 1. Vacíos — presente en el diseño, no cubierto por los CA

| # | Elemento | Evidencia |
|---|---|---|
| V1 | **Precio por tarifa** ($2.45 / $4 / $10) | Es el dato más prominente del componente; ningún CA exige mostrarlo. |
| V2 | **Icono de vehículo por tarifa** | Tres ilustraciones distintas en el mockup; sin requisito asociado. |
| V3 | **Catálogo y cantidad de tarifas** (Casual, Camping, De lujo — exactamente 3) | Los CA dicen "los tipos de tarifas disponibles" sin nombrarlos ni fijar cantidad. |
| V4 | **Tarifa preseleccionada al cargar** | "Casual" aparece resaltada en el mockup; ningún CA establece selección por defecto. |
| V5 | **Definición del resaltado** | El diseño lo resuelve con tarjeta blanca elevada + texto negro frente a texto gris; el CA solo dice "queda resaltada". |
| V6 | **Orden de presentación** | Las tres opciones aparecen en un orden fijo; los CA no definen criterio. |
| V7 | **Jerarquía tipográfica** | Nombre y precio con pesos y tamaños diferenciados; no especificado en CA. |

---

## 2. Inconsistencias — CA y diseño no alineados

| # | Inconsistencia | Detalle |
|---|---|---|
| I1 | **Formato de precio inconsistente en el propio diseño** | "$2.45" con dos decimales frente a "$4" y "$10" sin decimales, dentro del mismo componente. Los CA no fijan regla de formato, por lo que la discrepancia no se resuelve en ninguna fuente. |
| I2 | **Acción del usuario vs. estado preseleccionado** | El CA plantea la selección como acción ("el usuario puede seleccionar"); el mockup entrega el componente con una opción ya activa. No se puede determinar si el diseño representa el estado inicial o el posterior a un clic — son implementaciones distintas. |
| I3 | **Cardinalidad no declarada** | El CA dice "un tipo de tarifa" (ambiguo); el diseño solo insinúa selección única y excluyente al resaltar una sola opción. La regla no está escrita en ninguna fuente. |
| I4 | **"Disponibles" sin representación visual** | El CA usa la palabra *disponibles*, lo que implica que puede haber tarifas no disponibles. El diseño no incluye ningún estado para una tarifa deshabilitada o sin cobertura. |

---

## 3. Preguntas para el PO / Diseñador

### Precios
1. ¿Cuál es el formato oficial? ¿Se normaliza a dos decimales ($4.00, $10.00) o se omiten cuando el valor es entero? (ver I1)
2. ¿El precio es fijo por tarifa o se calcula según la ruta? Si depende de la ruta, ¿qué se muestra antes de que el usuario ingrese destino?
3. ¿Qué moneda representa el símbolo `$` y hay requisito de localización?

### Estado y comportamiento
4. ¿El mockup es el estado inicial de la pantalla o el resultado de un clic? ¿Existe tarifa por defecto y cuál? (ver I2, V4)
5. ¿La selección es única y excluyente? ¿Puede el usuario quedar sin ninguna tarifa seleccionada? (ver I3)
6. ¿La selección debe persistir al salir y volver a la pantalla, o al recargar?
7. ¿Qué cambia en el resto del flujo al seleccionar una tarifa distinta (total, extras, botón de pedido)?
8. ¿Existe especificación de los estados hover, focus, pressed, carga y error? No forman parte del material entregado.
9. ¿El área táctil activa es toda la tarjeta o solo el texto e icono?

### Catálogo
10. ¿El catálogo es fijo o proviene de un servicio y puede variar por ciudad, horario o disponibilidad? (ver V3)
11. Si una tarifa no está disponible, ¿se oculta, se deshabilita con etiqueta, o se muestra un mensaje? (ver I4)
12. ¿Cuál es el criterio de ordenamiento: precio ascendente, definición de negocio, u otro? (ver V6)
13. ¿Qué ocurre si el servicio devuelve más o menos de tres tarifas?

### Diseño visual y accesibilidad
14. El gris de "Camping" y "De lujo", ¿corresponde al estilo *no seleccionado* o al de *deshabilitado*? Si ambos estados existen, ¿cómo se diferencian?
15. ¿Se verificó la relación de contraste del texto gris contra el fondo según WCAG 2.1 AA (4.5:1 texto normal, 3:1 texto grande)? Se requieren los valores de color exactos para validarlo.
16. El recorte del contenedor en el borde derecho del mockup, ¿indica una lista desplazable horizontalmente? Si es así, ¿qué indicador visual señala que hay más contenido?
17. ¿Cómo se comporta el componente en pantallas angostas y cuántas opciones quedan visibles?
18. ¿Qué semántica se espera para lectores de pantalla (grupo de radio buttons u otra) y cómo se anuncia el estado seleccionado?
19. ¿Cómo se manejan nombres de tarifa largos o traducidos, y precios de más dígitos?

---

## Cobertura y recomendación

Los 3 CA entregados cubren visualización, selección y resaltado. El diseño aporta 7 elementos adicionales sin requisito que los respalde, por lo que no serían verificables contra los CA actuales.

Los puntos **I2, I3, I4 y la pregunta 1** deberían cerrarse antes de aceptar la historia: cambian el comportamiento esperado, no solo la apariencia.

---

## 4. Clasificación por tipo de zona gris

Método aplicado: lectura de todas las fuentes (Paso 1) + cinco preguntas reveladoras (Paso 2).

### Cobertura de fuentes (Paso 1)

De las cuatro fuentes que exige el método se dispuso de dos:

| Fuente | Disponible | Nota |
|---|---|---|
| Ticket / historia de usuario | No | No entregada |
| Criterios de aceptación | Sí | 3 criterios |
| Artefacto de diseño (Figma) | Parcial | Solo captura de imagen: sin tokens, medidas ni estados |
| Contexto de la tarea (comentarios, material vinculado) | No | No entregado |

El análisis se limita a lo verificable en las dos fuentes disponibles.

### Matriz de zonas grises (Paso 2)

| Tipo | Hallazgo | Pregunta que lo reveló |
|---|---|---|
| **Lenguaje vago** | "tipos de tarifas *disponibles*" — no define de qué depende la disponibilidad | ¿Hay palabras abiertas a interpretación? |
| **Lenguaje vago** | "queda *resaltada*" — no define el tratamiento; el diseño usa tarjeta blanca elevada + texto negro, pero eso no es requisito | ¿Hay palabras abiertas a interpretación? |
| **Lenguaje vago** | "*un* tipo de tarifa" — ¿uno a la vez, o uno cualquiera de la lista? | ¿Hay palabras abiertas a interpretación? |
| **Contradicción** | Formato de precio: $2.45 con decimales vs. $4 y $10 sin ellos, en el mismo componente | ¿Es igual en todas las fuentes? |
| **Contradicción** | CA plantea la selección como acción del usuario; el mockup la entrega ya aplicada | ¿Es igual en todas las fuentes? |
| **Contradicción** | El diseño muestra precio e iconos por tarifa; los CA no los mencionan | ¿Es igual en todas las fuentes? |
| **Suposición** | La selección es única y excluyente — solo lo insinúa el mockup | ¿Qué estamos asumiendo? |
| **Suposición** | "Casual" es la tarifa por defecto al cargar | ¿Qué estamos asumiendo? |
| **Suposición** | El catálogo son siempre estas tres tarifas, en este orden, por precio ascendente | ¿Qué estamos asumiendo? |
| **Suposición** | El gris de las opciones no elegidas significa *no seleccionado* y no *deshabilitado* | ¿Qué estamos asumiendo? |
| **Suposición** | El precio mostrado es fijo por tarifa y no depende de la ruta | ¿Qué estamos asumiendo? |
| **Estado indefinido** | La selección no se guarda o falla al aplicarse: ¿qué ve el usuario? | ¿Qué pasa si esto sale mal? |
| **Estado indefinido** | Estados hover, focus, pressed, deshabilitado y carga del componente | ¿Qué pasa si esto sale mal? |
| **Estado indefinido** | Persistencia de la selección al volver a la pantalla o recargar | ¿Qué pasa si esto sale mal? |
| **Estado indefinido** | Una tarifa existe pero no está disponible en la zona: ¿cómo se representa? | ¿Qué pasa en los extremos? |
| **Escenario faltante** | No hay ninguna tarifa disponible — estado vacío no diseñado | ¿Qué pasa en los extremos? |
| **Escenario faltante** | Falla la carga del catálogo — sin estado de error ni reintento | ¿Qué pasa si esto sale mal? |
| **Escenario faltante** | El servicio devuelve más o menos de tres tarifas | ¿Qué pasa en los extremos? |
| **Escenario faltante** | Nombres largos o traducidos y precios de más dígitos — desbordamiento del layout | ¿Qué pasa en los extremos? |
| **Escenario faltante** | Pantalla angosta: cuántas opciones se ven y cómo se accede al resto | ¿Qué pasa en los extremos? |

### Fuera del marco — falta de estándar aplicable

Los siguientes puntos no son zonas grises entre fuentes, sino ausencia de un estándar declarado. Se listan aparte para no forzarlos dentro de la clasificación:

- Relación de contraste del texto gris contra el fondo (WCAG 2.1 AA: 4.5:1 texto normal, 3:1 texto grande).
- Semántica esperada para lectores de pantalla y anuncio del estado seleccionado.
- Tamaño mínimo del objetivo táctil y navegación por teclado.
- Que el resaltado no dependa únicamente del color para comunicar la selección.
