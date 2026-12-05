---
title: "Riesgo en la ruta crítica: guía con Monte Carlo y PMBOK 8"
description: "Cómo tratar el riesgo en actividades críticas según PMBOK 8: holgura, rutas casi críticas, compresión y simulación de Monte Carlo con un caso resuelto."
pubDate: "2026-12-05"
image: "/images/blog/riesgo-ruta-critica-monte-carlo-pmbok-8.png"
category: "Project Management"
tags: ["PMBOK 8", "ruta crítica", "Monte Carlo", "riesgos", "gestión del cronograma"]
cta: "servicio-consultoria-pm"
---

Un cronograma con una fecha de fin única comunica una precisión que el proyecto no tiene. La ruta crítica indica qué actividades determinan esa fecha, pero no dice con qué probabilidad se cumple ni cuánta reserva hace falta para sostenerla. Este artículo recorre qué establece PMBOK 8 sobre el riesgo en actividades críticas, cómo se aplica la simulación de Monte Carlo para dimensionar la reserva de cronograma y qué se obtiene en un caso resuelto de siete actividades.

## Por qué el riesgo en la ruta crítica se traslada día por día

En el método de la ruta crítica (CPM), la holgura total de una actividad es el tiempo que puede demorarse sin retrasar la fecha de fin del proyecto. Las actividades de la ruta crítica tienen holgura total igual a cero. Por eso cada día de demora en una de ellas se traslada de forma directa y uno a uno a la fecha final. PMBOK 8 describe el método y el cálculo de la holgura en la Sección 5, Herramientas y técnicas (pp. 160-161).

Un ejemplo permite verlo. En la construcción de un centro de distribución, la habilitación municipal dura 90 días y tiene holgura cero. Si el organismo demora 15 días más de lo previsto, el proyecto termina 15 días después. La instalación de oficinas, con holgura de 10 días, absorbe una demora de 6 días sin mover la fecha. El mismo evento de riesgo, con la misma probabilidad y el mismo impacto en días, tiene consecuencias distintas según dónde cae en la red.

La conclusión práctica es que el registro de riesgos debe leerse junto con el cronograma. Un riesgo de impacto moderado sobre una actividad crítica pesa más que un riesgo de impacto alto sobre una actividad con holgura holgada.

## Qué indica PMBOK 8 sobre actividades críticas con riesgo

La Sección 5 de PMBOK 8 (PMI, 2025) reúne varias herramientas que se aplican a este problema.

El análisis de la red del cronograma incluye revisar la ruta crítica para identificar actividades de alto riesgo o con plazos de entrega largos, y cubrirlas con respuestas al riesgo o con reservas de cronograma. Las reservas se ubican en los puntos de convergencia de caminos, donde un atraso en cualquiera de ellos afecta lo que sigue (p. 197).

Las rutas casi críticas merecen vigilancia. Una actividad con holgura de 2 días y un riesgo de 5 días de impacto pasa a ser crítica si el riesgo ocurre. Revisar solo la ruta crítica determinista deja fuera caminos que están a pocos días de serlo.

La compresión del cronograma aplica únicamente sobre la ruta crítica, porque solo allí acortar una actividad acorta el proyecto. Las dos técnicas de PMBOK 8 son la aceleración (crashing), que suma recursos y costo, y la ejecución en paralelo (fast tracking), que superpone actividades y aumenta el riesgo y el retrabajo (pp. 196-197). Comprimir tiene un precio: reduce el plazo a cambio de costo o de riesgo adicional, de modo que conviene decidir sobre datos y no por intuición.

La simulación de Monte Carlo y el análisis de sensibilidad, que se representa con un diagrama de tornado, cuantifican el efecto combinado de las incertidumbres de duración sobre la fecha de fin (p. 197). El análisis de escenarios (what-if) complementa el cuadro al evaluar el efecto de eventos puntuales sobre el cronograma (p. 215).

## La simulación de Monte Carlo aplicada al cronograma

La técnica reemplaza la duración única de cada actividad por un rango y recalcula la red miles de veces. Los pasos son los siguientes.

1. Estimar para cada actividad tres duraciones: optimista, más probable y pesimista. Con ellas se define una distribución triangular, simple de justificar y suficiente para un primer análisis.
2. En cada iteración se sortea una duración por actividad dentro de su distribución y se calcula la red con el método de la ruta crítica, es decir, un pase hacia adelante respetando las dependencias.
3. Se registra la fecha de fin de esa iteración y se repite el proceso, en este caso 20.000 veces.
4. El resultado es una distribución de probabilidad de la duración total. Se leen en ella los percentiles (P50, P80, P90) y la probabilidad de cumplir cualquier fecha.

Dos resultados adicionales surgen de la misma corrida. El índice de criticidad (IC) indica en qué porcentaje de las iteraciones cada actividad integra la ruta crítica. La correlación entre la duración de cada actividad y la duración total mide la sensibilidad, y ordena las actividades en el tornado.

Un efecto que el cálculo determinista oculta es el sesgo de convergencia. Cuando dos caminos se encuentran en una actividad, el inicio de esa actividad depende del más lento de los dos. Con duraciones inciertas, el máximo de dos variables aleatorias es sistemáticamente mayor que el máximo de sus valores esperados. Por eso el plan determinista resulta optimista aun cuando cada estimación individual sea razonable.

## Caso resuelto: centro de distribución con siete actividades

El caso es ilustrativo y usa supuestos propios, no datos de un proyecto real. La red tiene siete actividades con estos rangos de duración, en días.

| Actividad | Optimista | Más probable | Pesimista |
|---|---|---|---|
| A. Permisos municipales | 70 | 90 | 150 |
| B. Obra civil | 150 | 180 | 240 |
| C. Instalaciones | 40 | 50 | 75 |
| D. Racks: fabricación y entrega | 60 | 90 | 150 |
| E. Instalación de racks | 20 | 25 | 40 |
| F. Habilitación de bomberos | 15 | 20 | 40 |
| G. Puesta en marcha | 10 | 15 | 25 |

Las dependencias son las siguientes. B sigue a A, y C sigue a B. D (fabricación de racks) corre en paralelo con la secuencia A, B, C. E (instalación de racks) necesita que terminen C y D. F (habilitación de bomberos) sigue a C. G (puesta en marcha) necesita que terminen E y F.

Con las duraciones más probables, la ruta crítica determinista es A, B, C, E, G, y el proyecto dura 360 días. La fabricación de racks (90 días) corre con amplia holgura frente a los 320 días de A, B y C. La habilitación de bomberos queda con 5 días de holgura respecto de la instalación de racks.

### Resultados de 20.000 iteraciones

| Indicador | Valor |
|---|---|
| Plan determinista | 360 días |
| Probabilidad de cumplir 360 días | 10 % |
| P50 | 393 días |
| P80 | 418 días |
| P90 | 430 días |
| Reserva de cronograma al P80 | 58 días (418 menos 360) |

![Histograma de la simulación de Monte Carlo con el plan de 360 días y los percentiles P50, P80 y P90](/images/blog/monte-carlo-ruta-critica-horizontal.png)

*Histograma de la duración total en 20.000 iteraciones, con el plan determinista (360 días) y los percentiles P50, P80 y P90. El tornado con el índice de criticidad (IC) de cada actividad se detalla más abajo.*

### Cómo leer el histograma

La línea naranja marca el plan determinista de 360 días. Queda en el extremo izquierdo de la distribución: solo en el 10 % de las iteraciones el proyecto termina en ese plazo o antes. Dos factores producen ese resultado. Los rangos son asimétricos, con colas pesimistas más largas que las optimistas, de modo que la media de cada actividad queda por encima de su valor más probable. Y la convergencia en E y en G suma el sesgo descrito antes.

Las líneas punteadas son los percentiles. Comprometer el P50 equivale a aceptar una probabilidad de incumplimiento del 50 %. El P80 y el P90 elevan la confianza a 80 % y 90 %, a cambio de fechas más largas. La distancia entre el plan determinista y el percentil elegido es la reserva de cronograma.

### Cómo leer el tornado y el índice de criticidad

| Actividad | Correlación con la duración total | Índice de criticidad |
|---|---|---|
| B. Obra civil | 0,70 | 100 % |
| A. Permisos municipales | 0,63 | 100 % |
| C. Instalaciones | 0,29 | 100 % |
| E. Instalación de racks | 0,12 | 69 % |
| G. Puesta en marcha | 0,12 | 100 % |
| F. Habilitación de bomberos | 0,07 | 31 % |
| D. Racks: fabricación y entrega | 0,00 | 0 % |

La obra civil y los permisos concentran la variabilidad del proyecto. Ahí deben ir las respuestas al riesgo: gestión anticipada de los permisos, contratos con plazos y penalidades, frentes de obra adicionales. La fabricación de racks tiene índice de criticidad de 0 %. Acelerarla con un costo adicional no acorta el proyecto, un dato que el cálculo determinista también permite intuir pero que la simulación confirma con una cifra. Cuando el atraso proviene de un proveedor, el efecto sobre costo y plazo se mide con valor ganado, como en [proveedor atrasado y EVM](/blog/proveedor-atrasado-valor-ganado-pmbok-8).

La habilitación de bomberos aparece como crítica en el 31 % de las iteraciones. Es una ruta casi crítica: con las duraciones más probables tiene 5 días de holgura, pero su cola pesimista (40 días) la convierte en camino determinante casi una de cada tres veces. Monitorearla es una decisión justificada por los datos.

## Cómo elegir el nivel de confianza y justificar la reserva

La elección entre P50, P80 y P90 es una decisión de gestión, no un resultado del modelo. La diferencia entre las reservas de contingencia y de gestión se explica en [reserva de contingencia vs. de gestión en PMBOK 8](/blog/reservas-contingencia-gestion-pmbok-8). Depende de la penalidad por incumplir, del costo de mantener la reserva y del apetito de riesgo del patrocinador.

Un criterio habitual consiste en comprometer fechas hacia el cliente o el patrocinador con un percentil alto (P80 o P90) y administrar internamente el equipo con el plan determinista o un percentil menor. La reserva de cronograma queda así identificada, cuantificada y bajo control del gerente del proyecto, en lugar de repartirse de forma encubierta dentro de cada actividad.

En el caso, comprometer 418 días en lugar de 360 requiere explicar 58 días de reserva. La explicación se apoya en tres hechos: los rangos de duración documentados, la probabilidad del 10 % de cumplir el plan determinista y la concentración del riesgo en dos actividades identificadas. Es un argumento verificable y reproducible, lo que lo distingue de una holgura agregada por prudencia.

## Limitaciones del ejemplo

El modelo asume que las duraciones de las actividades son independientes entre sí. En la práctica suelen existir correlaciones, por ejemplo cuando un mismo contratista ejecuta dos actividades o cuando un factor climático afecta varias. Ignorarlas subestima la dispersión del resultado.

Las distribuciones triangulares simplifican la forma de la incertidumbre. Los rangos del ejemplo son supuestos ilustrativos, y en un proyecto real deben surgir de datos históricos o de estimación experta documentada.

El modelo trata la incertidumbre de duración (variabilidad de estimaciones) pero no incorpora eventos de riesgo discretos con probabilidad propia, como una huelga o un rechazo de permiso. Esos eventos pueden modelarse como actividades condicionales o tratarse con el análisis de escenarios.

Por último, la simulación es un insumo para decidir y no reemplaza al juicio del gerente del proyecto. Un modelo con supuestos débiles produce resultados precisos en apariencia y poco confiables en la práctica.

## Resumen de la técnica

La ruta crítica determinista indica qué actividades vigilar. La simulación de Monte Carlo indica con qué probabilidad se llega a una fecha y cuánta reserva de cronograma se necesita para sostener el compromiso. En el caso resuelto, un plan de 360 días tiene una probabilidad del 10 % de cumplirse, y comprometer el P80 requiere una reserva de 58 días, concentrada en la gestión de dos actividades: obra civil y permisos.

## Bibliografía y referencias

- Project Management Institute (2025). *PMBOK Guide, 8.ª edición*. Sección 5, Herramientas y técnicas: método de la ruta crítica y holgura total (pp. 160-161); nivelación de recursos (p. 193); compresión del cronograma, aceleración y ejecución en paralelo (pp. 196-197); análisis de la red, simulación de Monte Carlo y análisis de sensibilidad (p. 197); análisis de escenarios (p. 215).
- Caso ilustrativo: simulación propia de 20.000 iteraciones con distribuciones triangulares. Los rangos son supuestos de ejemplo y no corresponden a un proyecto real.
