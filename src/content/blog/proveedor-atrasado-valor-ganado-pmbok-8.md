---
title: "Proveedor atrasado y EVM: cómo replanificar (PMBOK 8)"
description: "Un proveedor entrega 6 semanas tarde. Cómo medir, pronosticar y replanificar con valor ganado según el PMBOK 8, con cálculos completos para cada decisión."
pubDate: "2026-11-28"
image: "/images/blog/proveedor-atrasado-valor-ganado-pmbok-8.jpg"
category: "Project Management"
tags: ["valor ganado", "EVM", "PMBOK 8", "control de costos", "gestión del cronograma"]
---

Cuando un proveedor entrega con retraso, el SPI baja y la tentación es replanificar de inmediato. El valor ganado permite hacerlo con método: medir el desvío, pronosticar el costo final, comprobar el efecto en la ruta crítica y recién entonces decidir qué cambio se solicita y contra qué línea base se mide.

Este artículo recorre un caso completo, con todas las cuentas, y muestra qué ocurre en los tres resultados posibles de la solicitud de cambio: aprobada, aplazada o rechazada. Las fórmulas y los criterios provienen de la Guía del PMBOK, 8.ª edición (PMI, 2025).

## El caso: proyecto de USD 95.000 en el mes 3

Un proyecto tiene un presupuesto al cierre (BAC) de USD 95.000. Al terminar el mes 3 estaba planificado haber completado trabajo por USD 38.000, el 40% del BAC. En ese momento un proveedor entrega su componente 6 semanas tarde. Los datos registrados son los siguientes.

| Dato | Sigla | Valor (USD) |
| --- | --- | --- |
| Presupuesto al cierre | BAC | 95.000 |
| Valor planificado | PV | 38.000 |
| Valor ganado | EV | 30.400 |
| Costo real | AC | 34.000 |

El valor ganado equivale al 32% del BAC. Las cifras son ilustrativas: sirven para mostrar el razonamiento, y en un proyecto real salen del cronograma y de la contabilidad de costos.

## Paso 1: medir el desvío con SV, SPI, CV y CPI

La Tabla 5-1 del PMBOK 8 define cuatro medidas de desvío. Las dos primeras describen el cronograma y las dos últimas, el costo.

| Medida | Fórmula | Cuenta | Lectura |
| --- | --- | --- | --- |
| SV | EV − PV | 30.400 − 38.000 = −7.600 | Atrasado respecto del plan |
| SPI | EV / PV | 30.400 / 38.000 = 0,80 | Se completó el 80% del trabajo planificado |
| CV | EV − AC | 30.400 − 34.000 = −3.600 | Sobre el costo presupuestado |
| CPI | EV / AC | 30.400 / 34.000 = 0,89 | Cada USD gastado produjo USD 0,89 de valor |

El atraso del proveedor explica el SPI. El CPI de 0,89 indica, además, que el trabajo realizado costó más de lo presupuestado. Son dos desvíos con causas distintas y conviene tratarlos por separado antes de pedir un cambio.

## Paso 2: pronosticar el costo final con el EAC

El EAC (estimación al cierre) es el costo real más la estimación para completar (ETC). La Tabla 5-1 ofrece una fórmula para cada supuesto sobre el trabajo restante. El VAC (variación al cierre) resulta de BAC − EAC.

| Supuesto sobre el trabajo restante | Fórmula del EAC | Cuenta | EAC | ETC | VAC |
| --- | --- | --- | --- | --- | --- |
| El desvío no se repite | AC + (BAC − EV) | 34.000 + 64.600 | 98.600 | 64.600 | −3.600 |
| El CPI actual se mantiene | BAC / CPI | 95.000 / 0,894 | 106.250 | 72.250 | −11.250 |
| CPI y SPI influyen en el trabajo restante | AC + (BAC − EV) / (CPI × SPI) | 34.000 + 64.600 / 0,7153 | 124.313 | 90.313 | −29.313 |
| Nuevo plan con ETC reestimado | AC + ETC reestimado | 34.000 + 70.000 | 104.000 | 70.000 | −9.000 |

Elegir el supuesto es un juicio profesional. Si el atraso fue un hecho puntual y ya resuelto, la primera variante es defendible. Si las causas de la baja eficiencia siguen vigentes, corresponden la segunda o la tercera. La cuarta aplica cuando el plan original dejó de ser válido y el trabajo restante se reestima de abajo hacia arriba. El ETC de USD 70.000 de esa fila es un supuesto ilustrativo.

## Paso 3: calcular el TCPI para saber qué exige cada camino

El TCPI (índice de desempeño para completar) es la eficiencia de costo que debe lograrse con el trabajo restante para alcanzar un objetivo de gestión. Según el PMBOK 8, si el BAC ya no es viable corresponde considerar el EAC previsto, y una vez aprobado el EAC puede sustituir al BAC en el cálculo.

| Objetivo | Fórmula | Cuenta | TCPI | Lectura |
| --- | --- | --- | --- | --- |
| BAC original de 95.000 | (BAC − EV) / (BAC − AC) | 64.600 / 61.000 | 1,06 | Exige rendir 1,06 contra el 0,89 actual, una mejora cercana al 18% |
| EAC de 106.250 | (BAC − EV) / (EAC − AC) | 64.600 / 72.250 | 0,89 | Alcanza con sostener el rendimiento actual |
| BAC nuevo de 106.250 | (BAC nuevo − EV) / (BAC nuevo − AC) | 75.850 / 72.250 | 1,05 | Exige una mejora cercana al 17% |
| EAC de 104.000 (ETC reestimado de 70.000) | (BAC − EV) / (EAC − AC) | 64.600 / 70.000 | 0,92 | Exige una mejora cercana al 3% |

Un TCPI muy superior al CPI actual indica que cerrar dentro del presupuesto original exige una mejora difícil de lograr. Esa lectura es la que sostiene la conversación con el patrocinador sobre si el BAC sigue siendo realista.

## Paso 4: leer la ruta crítica antes de decidir

El SPI mide valor, no tiempo. Un SPI de 0,80 no equivale a un 20% de atraso en la fecha final. La fecha la determina la ruta crítica, la secuencia de actividades más larga del proyecto, y el PMBOK 8 distingue ambos análisis al tratar el monitoreo del cronograma.

La primera pregunta es si la entrega del proveedor está en la ruta crítica. Si lo está, las 6 semanas se trasladan a la fecha de cierre salvo que se actúe. Si no lo está, la holgura de las actividades puede absorber parte o todo el atraso, y el SPI bajo describe un desvío que no mueve la fecha.

Cuando el atraso sí afecta la fecha, el PMBOK 8 ofrece estas técnicas para recuperarla:

- Compresión por adición de recursos (crashing): acorta la duración con el menor costo incremental posible.
- Ejecución en paralelo (fast tracking): superpone actividades que estaban en secuencia y aumenta el riesgo de retrabajo.
- Optimización de recursos y ajuste de adelantos y retrasos entre actividades.
- Análisis de escenarios (what-if) para comparar el efecto de cada alternativa sobre la fecha.

Cada técnica cambia el costo o el riesgo, y por eso el análisis del cronograma debe preceder a la decisión sobre el cambio.

## Paso 5: decidir la solicitud de cambio

La solicitud se evalúa en el proceso Evaluar e Implementar Cambios. Según el PMBOK 8, la persona designada, por ejemplo el patrocinador o el director del proyecto, aprueba, aplaza o rechaza el cambio, y las líneas base solo se modifican a través del control integrado de cambios. Cada resultado define contra qué se miden los indicadores desde ese momento.

### Camino 1: la solicitud se aprueba

Hay dos variantes.

**1A. Recuperar tiempo sin cambiar el BAC.** Se aplica compresión y el trabajo restante se reestima: con un ETC de USD 70.000 (supuesto ilustrativo), EAC = 34.000 + 70.000 = 104.000 y VAC = 95.000 − 104.000 = −9.000. El TCPI sobre ese EAC es 64.600 / 70.000 = 0,92. Como el EAC supera al BAC, hay que definir de dónde sale la diferencia de 9.000, por ejemplo de la reserva de gestión.

**1B. Mover la fecha y actualizar la línea base.** Se acepta el corrimiento de 6 semanas y el BAC pasa a 106.250, el EAC calculado con el CPI actual. El VAC contra la nueva base es 106.250 − 106.250 = 0 y el TCPI es 75.850 / 72.250 = 1,05. Los indicadores se miden desde entonces contra la línea base nueva y el EV histórico se conserva.

### Camino 2: la solicitud se aplaza

La línea base vigente sigue siendo la referencia, de modo que los indicadores no cambian: SPI 0,80, CPI 0,89, EAC 106.250 y VAC = 95.000 − 106.250 = −11.250. Se registra el cambio diferido, se fija una fecha de decisión y se evalúa el impacto sobre la ruta crítica. Aplazar no detiene la variación: sigue acumulándose mientras no haya decisión.

### Camino 3: la solicitud se rechaza

Se sostiene la línea base original de USD 95.000. El TCPI es 64.600 / 61.000 = 1,06, contra un CPI actual de 0,89, una mejora cercana al 18% (1,06 / 0,89 − 1). Si esa mejora no llega, el resultado es un EAC de 106.250 y un VAC de −11.250, que deben cubrirse con reservas autorizadas o escalarse al patrocinador. Rechazar el cambio no elimina el atraso del proveedor: traslada la variación al costo del proyecto.

## Comparativa de todos los caminos

Los cuatro caminos usan las mismas fórmulas. Cambian la línea base de referencia, el EAC y la lectura del VAC.

| Camino | BAC de referencia | EAC | VAC | TCPI sobre el BAC vigente | TCPI sobre el EAC | Condición |
| --- | --- | --- | --- | --- | --- | --- |
| 1A. Aprobada, recuperando tiempo | 95.000 | 104.000 | −9.000 | 1,06 | 0,92 | Compresión del cronograma y fuente para cubrir 9.000 |
| 1B. Aprobada, con línea base nueva | 106.250 | 106.250 | 0 (contra la base nueva) | 1,05 | 1,05 | Se actualizan las líneas base de cronograma y de costos |
| 2. Aplazada | 95.000 | 106.250 | −11.250 | 1,06 | 0,89 | La variación sigue acumulándose hasta la decisión |
| 3. Rechazada | 95.000 | 106.250 | −11.250 | 1,06 | 0,89 | Mejora cercana al 18% o reservas autorizadas |

Cifras en USD. El EAC de 106.250 usa el CPI actual y el de 104.000 usa un ETC supuesto de 70.000. El TCPI sobre el BAC vigente mide el esfuerzo para cerrar en el presupuesto de referencia; el TCPI sobre el EAC, el esfuerzo para cerrar en el costo pronosticado.

## Cómo cambia el cronograma en cada camino

El valor ganado mide valor, no tiempo, de modo que cada decisión también se lee en el cronograma. Para el caso se usa un cronograma simplificado, con 1 mes igual a 4 semanas y las dependencias de los entregables de la EDT. El componente del proveedor está en la ruta crítica, junto con el contrato, la solución integrada, las pruebas, la puesta en operación y el cierre. El plan del proyecto, los dos documentos de diseño y los módulos internos tienen holgura.


| Camino | Cierre pronosticado | Desvío respecto de la línea base | Qué ocurre en el cronograma |
| --- | --- | --- | --- |
| Línea base | Semana 32 (mes 8) | 0 | Plan original. |
| 1A. Aprobada, recuperando tiempo | Semana 32 | 0 | La solución integrada se comprime de 8 a 5 semanas con más recursos y las pruebas empiezan 3 semanas antes, superpuestas con el final de la integración. El atraso se recupera a cambio de más costo y más riesgo de retrabajo. |
| 1B. Aprobada, con línea base nueva | Semana 38 (mes 10) | 6 semanas | Todas las actividades posteriores al componente se desplazan 6 semanas y la línea base nueva fija esa fecha. |
| 2. Aplazada | Semana 38 | 6 semanas | La línea base vigente no cambia y el pronóstico se aleja de ella mientras no haya decisión. |
| 3. Rechazada | Semana 38 | 6 semanas | Se mantiene la línea base original. La diferencia debe recuperarse con otras acciones o escalarse al patrocinador. |

El atraso se traslada completo a la fecha de cierre porque el componente está en la ruta crítica y todo lo que sigue depende de su entrega. En el camino 1A, el cierre se mantiene en la semana 32 solo porque la compresión de 3 semanas y la ejecución en paralelo de otras 3 suman las 6 del atraso. En un proyecto real, cada una de esas técnicas debe estimarse con su costo y su riesgo antes de aprobarse.

## La planilla para aplicarlo a un proyecto propio

Todas las cuentas de este caso están armadas en una planilla de Excel con fórmulas vivas. Empieza por una EDT del caso con valor económico asignado: el presupuesto de USD 95.000 se reparte entre once entregables, redactados como sustantivos, y los que estaban planificados hasta el cierre del mes 3 suman USD 38.000, el 40% del BAC. De ahí salen el PV, el EV y el AC que usa el resto del artículo.


La EDT también explica de dónde vienen los desvíos. El componente del proveedor es un entregable tipo hito, de USD 7.600, que debía estar entregado en el mes 3 y no lo estaba, de modo que concentra todo el atraso: el SV de −7.600 es exactamente su valor. El sobrecosto de USD 3.600 se reparte entre varios entregables e incluye USD 500 de gestión del proveedor, que no genera valor ganado; por eso el CPI y el SPI tienen causas distintas. Los valores por entregable y los costos reales son supuestos ilustrativos, armados para que los totales coincidan con los datos del caso.

Con esos datos la planilla calcula SV, SPI, CV y CPI, las cuatro variantes de EAC, el TCPI para cada objetivo y la comparativa de los caminos, con un gráfico del EAC según la decisión y un diagrama de Gantt para cada camino.


[Descargar la planilla de valor ganado (Excel)](/descargas/plantilla-valor-ganado-proveedor-atrasado.xlsx)

La planilla tiene siete hojas:

- Guía: el paso a paso, el significado de cada color, el glosario de indicadores con los valores del caso y la explicación de cada camino.
- EDT del caso: los entregables con su valor económico, de donde salen el PV, el EV y el AC.
- Datos e indicadores: BAC, PV, EV, AC, el ETC reestimado y los indicadores SV, SPI, CV y CPI.
- EAC y TCPI: las cuatro variantes del EAC y el TCPI para cada objetivo, con notas sobre cuándo usar cada variante y cómo leer cada TCPI.
- Caminos: la comparativa de las cuatro decisiones, con el gráfico del EAC y lo que implica cada camino.
- Gantt de los caminos: el cronograma de cada decisión, dibujado con celdas coloreadas.
- Gantt gráficos: el mismo cronograma con gráficos de barras.

En las dos hojas de Gantt se pueden modificar el atraso del proveedor, la compresión y la ejecución en paralelo, y los diagramas se redibujan solos.

Se editan las celdas azules con fondo amarillo. En la EDT: la fecha de corte, el mes de entrega y el presupuesto de cada entregable, el % planificado de los de avance continuo, el avance real y el costo real. En la hoja de datos: el ETC reestimado. Si se cambia la fecha de corte, el % planificado de los entregables de avance continuo debe actualizarse a mano, porque no se recalcula solo. Los entregables tipo hito ganan su valor completo solo al entregarse.

Para usarla con un proyecto real, el EV tiene que salir del cronograma y el AC de la contabilidad de costos.

Si el seguimiento ya se hace con tableros, el mismo cálculo puede vivir en un reporte automatizado: es lo que se trabaja en [control de proyectos con Power BI](/servicios/control-de-proyectos-power-bi/), y hay más recursos en la sección de [herramientas](/herramientas/).

## Cómo actualizar la línea base sin perder la historia

Aprobado el cambio, el control integrado de cambios habilita la actualización de las líneas base de cronograma y de costos. Lo que se actualiza es la referencia hacia adelante. El valor ganado acumulado hasta la fecha de corte se conserva, porque describe trabajo ya realizado y aceptado.

Conviene dejar por escrito el motivo del cambio, con la causa del atraso del proveedor, la versión anterior de las líneas base y la fecha desde la cual rige la nueva. Sin ese registro, la serie histórica de SPI y CPI pierde trazabilidad y los informes posteriores no se pueden comparar con los anteriores.

A partir de la fecha de corte, el PV se recalcula sobre la línea base nueva y el tablero debe indicar qué versión está vigente, para que nadie lea un número nuevo contra un plan viejo. Un VAC de 0 contra la base nueva convive con una variación de 11.250 contra la original, y la dirección debe ver las dos.

## Errores frecuentes al replanificar con valor ganado

- Leer el SPI como un porcentaje de atraso en la fecha final, cuando mide valor y la fecha depende de la ruta crítica.
- Informar un solo EAC sin explicar el supuesto, en lugar de mostrar al menos dos variantes y justificar la elegida.
- Modificar la línea base fuera del control integrado de cambios, o reiniciar el EV al hacerlo, con lo que se borra la evidencia del desvío.
- Aplazar la solicitud sin fecha de decisión y sin seguir la variación acumulada mientras tanto.

## Preguntas frecuentes

### ¿Cómo se calcula el EAC cuando un proveedor se atrasa?

El PMBOK 8 ofrece varias fórmulas según el supuesto sobre el trabajo restante. Si el CPI actual se mantiene, EAC = BAC / CPI. Si el desvío no se repite, EAC = AC + (BAC − EV). Si el plan dejó de ser válido, EAC = AC + ETC reestimado.

### ¿Un SPI de 0,80 significa que el proyecto terminará 20% más tarde?

No necesariamente. El SPI compara valor ganado con valor planificado y no usa la ruta crítica. La fecha final depende de si la actividad atrasada pertenece a esa ruta y de cuánta holgura tengan las demás.

### ¿Cuándo corresponde actualizar la línea base?

Cuando el cambio fue aprobado por la persona designada a través del control integrado de cambios y el plan original dejó de ser una referencia válida. Hasta entonces, los indicadores se miden contra la línea base vigente.

### ¿Qué informa el TCPI que no informa el CPI?

El CPI describe el rendimiento pasado. El TCPI indica el rendimiento que hará falta en el trabajo restante para cerrar en el BAC o en el EAC, y permite juzgar si ese objetivo es alcanzable.

## Conclusión

Un proveedor atrasado no obliga a replanificar de inmediato. Primero se mide el desvío, se pronostica el costo con un supuesto explicado, se verifica el efecto en la ruta crítica y se calcula qué rendimiento exige cada objetivo. Con esa información, la solicitud de cambio llega a la decisión con números: aprobarla actualiza la línea base y conserva el historial, aplazarla deja la variación corriendo y rechazarla traslada el costo al proyecto.

Un tablero que muestre EAC, VAC y TCPI junto con la versión de línea base vigente hace visible cada una de esas consecuencias. Más contenido sobre gestión de proyectos con el PMBOK 8 se publica en la [newsletter](https://valeriayashanpm.substack.com). Para aplicar este análisis a un proyecto concreto, se puede [consultar por acá](/contacto/).

## Referencias

- Project Management Institute (2025). Una guía para el conjunto de conocimientos de la dirección de proyectos (Guía del PMBOK), 8.ª edición. Tabla 5-1, Resumen de los cálculos del valor ganado.
- Project Management Institute (2025). Guía del PMBOK, 8.ª edición. Evaluar e Implementar Cambios.
- Project Management Institute (2025). Guía del PMBOK, 8.ª edición. Monitorear y Controlar el Cronograma.
