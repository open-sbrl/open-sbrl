# open-sbrl

**open-sbrl** = **open** (abierto) + **SB** (*Speed Breeding*) + **RL** (*Reinforcement Learning*, aprendizaje por refuerzo).

**Descubrir, con aprendizaje por refuerzo, nuevas "recetas" para acelerar la germinación y el crecimiento de plantas, y compartirlas junto con un sistema abierto y replicable.**

> Estado: 🌱 idea / fase de bases. Todavía no hay código ni resultados. Este documento define el rumbo del proyecto.

---

## ¿De qué va?

Acortar el ciclo de una planta (de semilla a cosecha) significa más cosechas por año con el mismo espacio, agua y trabajo. Las condiciones óptimas para lograrlo suelen definirse a mano y a partir de recetas conocidas; este proyecto propone explorarlas de forma automática.

`open-sbrl` (*open speed-breeding with reinforcement learning*) busca construir un sistema abierto en el que una IA controla el ambiente de cultivo (luz, riego, temperatura, etc.) y **aprende por sí misma qué estrategias aceleran más a la planta**, en lugar de aplicar una receta fija escrita por humanos.

## ¿Y Speed Breeding?

Ya existe una técnica llamada **Speed Breeding** (usada en la investigación agrícola, incluso por el INTA en Argentina). Consiste en acortar los ciclos de cultivo con condiciones controladas, por ejemplo fotoperíodos largos (~22 h de luz), temperatura y riego fijos. Es un antecedente valioso y este proyecto no pretende reemplazarlo.

La diferencia está en dos ejes:

| | Speed Breeding clásico | open-sbrl |
|---|---|---|
| **Cómo se define la receta** | Protocolos conocidos y fijos (X horas de luz, Y cantidad de agua) | Una política aprendida por RL que **explora y descubre** recetas nuevas |
| **Qué se optimiza** | Condiciones estables | Estrategias **dinámicas en el tiempo** (secuencias, ritmos, estrés y recuperación) |
| **Objetivo principal** | Acelerar ciclos para mejoramiento genético | Acelerar germinación y crecimiento descubriendo estrategias nuevas |
| **Sensado** | Variables ambientales | Ambientales + óptico avanzado (multiespectral, térmico) |

### El tipo de pregunta que queremos poder explorar

Las recetas clásicas de Speed Breeding fijan valores (aunque hay técnicas dinámicas en otras áreas). Un agente puede explorar *secuencias* de forma sistemática. Por ejemplo:

> ¿Qué pasa si se somete a la planta a ciclos de sed → riego → sed → riego? ¿Hay un patrón de estrés y recuperación que la haga germinar o crecer más rápido?

Esta idea no es nueva en la fisiología vegetal; existe bajo otros nombres:

- ***Seed priming* (acondicionamiento de semillas):** técnica clásica que consiste en hidratar la semilla de forma controlada, sin dejar que llegue a germinar, y a veces secarla de nuevo antes de sembrar. Así arranca ya "preparada" y germina más rápido y parejo. Las variantes con ciclos de hidratación-deshidratación son justamente un *agua → seca → agua → seca*.
- ***Drought priming* o memoria de estrés:** exponer la planta a sequías leves previas que la preparan para responder mejor después.
- **Riego deficitario regulado** y **humedecer-secar alternado** (usado en arroz): manejo del riego con estrés controlado.

Estas técnicas se estudiaron sobre todo para mejorar tolerancia al estrés, uniformidad o eficiencia hídrica, y mucho menos como una búsqueda sistemática y automática de **secuencias que minimicen el tiempo de ciclo**. Ahí es donde queremos aportar: no inventar el concepto, sino explorar de forma guiada el espacio de combinaciones (cuánta sed, cuánto dura, cuántas veces, en qué etapa) y ver si aparece algo mejor que lo conocido.

No sabemos si funciona. Es una hipótesis de investigación, no una promesa.

## Antecedentes y trabajo relacionado

Este proyecto se apoya en trabajo previo y no parte de cero. Resumen de lo que ya existe, para ubicar qué aportamos:

- **Speed Breeding:** ciclos acelerados con luz prolongada y condiciones controladas (ver sección anterior).
- **Control de invernaderos con IA:** el [*Autonomous Greenhouse Challenge*](https://wur.nl/en/news-wur/Show/Artificial-intelligence-beats-grower-in-Autonomous-Greenhouse-Challenge-20192020.htm) (Wageningen) enfrentó equipos con IA contra cultivadores expertos. En la edición 2019-2020 (tomate cherry), todos los equipos con IA superaron al cultivador de referencia. Hay además bastante literatura de RL y optimización bayesiana para clima de invernadero.
- **Recetas abiertas de cultivo:** el [*Personal Food Computer*](https://media.mit.edu/projects/personal-food-computer/overview) de MIT OpenAg registraba las condiciones de cada cultivo como "recetas climáticas" compartibles y open source. El proyecto [se cerró en 2020](https://hackaday.com/2020/05/21/open-agriculture-initiative-shuttered-amid-scandal) en medio de una polémica; sus diseños siguen documentados.
- **Automatización de huerta abierta:** [FarmBot](https://hackaday.io/project/2552-farmbot-open-source-cnc-farming), un robot cartesiano open source que planta y riega sobre una grilla con cámara. Está orientado a huerta, no a exploración de recetas ni a sensado espectral.
- **Kits comerciales de consumo** (por ejemplo Gardyn o Click & Grow): armarios o muebles de cultivo con luz y riego automáticos. Según nuestro conocimiento son cerrados, con recetas definidas por el fabricante (no verificado en detalle).
- **Recetas de luz con ML** en agricultura vertical.
- **Detección de estrés con sensado óptico:** imagen hiperespectral, térmica y fluorescencia de clorofila son áreas muy estudiadas en fenotipado de plantas.
- **Fisiología del estrés:** *seed priming*, *drought priming*, riego deficitario (ver arriba).

**Lo que no encontramos:** un kit que combine a la vez hardware y software abiertos, sensado espectral/térmico por planta, un agente que explore recetas dinámicas por su cuenta y un registro de datos pensado para estudio posterior. Esta búsqueda no fue exhaustiva, y las correcciones son bienvenidas.

**Qué esperamos aportar:** una plataforma **abierta y replicable** de lazo cerrado, con un objetivo explícito de velocidad (tiempo hasta un estadio), exploración automática de **estrategias dinámicas** y sensado espectral como **guardián de seguridad**, con el intento de distinguir estrés útil de daño. También publicar datos y fracasos con replicación por terceros.

**Expectativas realistas:** la fotosíntesis tiene un techo y el estrés suele frenar el crecimiento, así que las mejoras pueden ser modestas. Parte del valor del proyecto es medir cuánto margen real hay por encima de las recetas conocidas. Y aunque se llegue a ese techo, el resultado es igualmente valioso: queda un **sistema de cultivo automatizado, abierto y funcional**, listo para que la comunidad lo adapte, lo extienda y lo use a su gusto.

## Objetivos

1. **Un agente de RL** que controle actuadores (luz, riego, y otros según el kit) y aprenda políticas que reduzcan el tiempo hasta un hito medible (germinación, tamaño, cosecha).
2. **Un sistema abierto y replicable** (hardware + firmware + software), documentado para que cualquiera pueda construirlo.
3. **Recetas y datos abiertos**: todo lo que se descubra, incluidos los fracasos, se publica para que otros puedan reproducirlo y mejorarlo.
4. **Posibilidad de pedir un kit armado** a quien no quiera construirlo desde cero.

## Cómo pensamos abordarlo

El gran desafío del RL con plantas es que **el feedback es lento** (días o semanas por experimento) y cada experimento consume plantas reales. Por eso el enfoque no es "RL puro desde cero", sino un conjunto de capas:

- **Medición barata y continua**: sensores de humedad de sustrato, temperatura, humedad ambiente, luz, y cámara para estimar crecimiento por visión (área foliar, altura, etc.).
- **Definir bien la recompensa**: por ejemplo, tiempo hasta germinación o hasta cierto tamaño/estadio, penalizando muerte de la planta, consumo de agua y de energía.
- **Exploración eficiente en datos**: bandits, optimización bayesiana y RL *offline*/basado en modelos antes que RL "ingenuo" que necesitaría miles de episodios.
- **Muchas unidades pequeñas en paralelo**: lotes de bandejas/macetas con distintas políticas a la vez, con controles sin intervención para comparar.
- **Simulación como apoyo, no como verdad**: modelos de crecimiento (o modelos aprendidos de los propios datos) para pre-filtrar ideas, validando siempre en plantas reales.
- **Límites de seguridad duros**: el agente explora dentro de rangos que no matan la planta ni dañan el hardware (por ejemplo, tope de horas de sequía).
- **Detección temprana de estrés invisible**: ver la sección siguiente.
- **Rigor experimental**: repeticiones, grupos control y registro completo para que un "descubrimiento" no sea ruido o un artefacto.

## Llevar la planta al límite, con red de seguridad

Un agente de RL que busca acelerar el crecimiento va a tender, por diseño, a **empujar a la planta hacia sus límites**: más estrés hídrico, más luz, ciclos más agresivos. Ahí aparece el riesgo central del proyecto: la planta puede estar sufriendo daño mucho antes de que se note a simple vista, y cuando se ve (hojas caídas, amarillas, necrosis) ya es tarde para el experimento y a veces para la planta.

Por eso el sistema no se apoya solo en sensores ambientales. La idea es **equipar cada unidad con sensado óptico avanzado** para ver lo que el ojo humano no ve:

- **Cámaras multiespectrales / hiperespectrales** (o NIR) para calcular índices de vegetación (NDVI y similares) y detectar cambios en clorofila, contenido de agua y estado fisiológico.
- **Fluorescencia de clorofila** como indicador temprano de estrés fotosintético.
- **Imagen térmica** para detectar cierre de estomas y estrés hídrico por la temperatura de la hoja.
- **Cámara RGB** para el seguimiento de morfología y crecimiento.

Estas señales cumplen tres funciones:

1. **Como parte de la observación del agente**: la IA aprende con información fisiológica de la planta, no solo con "cuánta agua le di".
2. **Como guardián de seguridad**: si los indicadores muestran estrés más allá de lo tolerable, el sistema **interrumpe o revierte la acción del agente** (por ejemplo, riega o baja la luz), aunque la política quiera seguir. La recompensa también penaliza llegar a esas zonas.
3. **Como registro documental para análisis posterior**: todas las imágenes y mediciones se guardan de forma continua, sincronizadas con las acciones del agente y las variables ambientales. Así, cuando una receta funciona (o falla), se puede **reconstruir qué pasó** y estudiarlo después, no solo mirar el resultado final.

### Registro y análisis posterior

La idea de fondo es que el sensado no sirva solo para decidir en el momento, sino para **generar un dataset que se pueda estudiar a posteriori**:

- **Línea de tiempo completa por planta:** acciones del agente, ambiente, imágenes espectrales/térmicas/RGB y resultado final, todo con marcas de tiempo.
- **Cruce de información:** correlacionar señales ópticas con eventos (un ciclo de sed, un cambio de luz) y con el desenlace (crecimiento más rápido, daño, muerte) para buscar patrones que a simple vista no se ven.
- **Alertas aprendidas:** a partir de esos cruces, identificar **señales que preceden a un problema** y convertirlas en alertas tempranas. Por ejemplo, un cambio en cierto índice espectral que suele aparecer días antes de que una planta se dañe. Estas alertas pueden alimentar luego el guardián de seguridad.
- **Hallazgos inesperados:** los datos pueden mostrar efectos que no se estaban buscando, y sirven para formular nuevas hipótesis.
- **Reproducibilidad:** al publicar estos registros como datos abiertos, otros pueden revisar, reanalizar y cuestionar los resultados.

Esto implica requisitos concretos: almacenamiento suficiente (las imágenes espectrales pesan), sincronización de tiempos entre sensores, calibración consistente y metadatos bien definidos para que los datos sean comparables entre corridas.

La hipótesis es que así se puede explorar con agresividad sin matar plantas de forma constante, y que la distinción entre *estrés útil* (el que podría acelerar) y *daño* se pueda aprender de los datos. Es un punto de investigación abierto: no sabemos de antemano qué firma espectral separa uno de otro, y es parte de lo que el proyecto busca averiguar.

## Hoja de ruta (borrador)

- [ ] **Fase 0, Bases**: README, licencias, definición de especie piloto y métricas.
- [ ] **Fase 1, Hardware mínimo**: una unidad de cultivo con sensores, luz y riego controlables, y lista de materiales (BOM).
- [ ] **Fase 1b, Sensado óptico**: integrar cámaras multiespectrales/térmicas y validar qué indicadores anticipan el estrés antes de que sea visible.
- [ ] **Fase 1c, Registro de datos**: pipeline de captura sincronizada (imágenes, sensores, acciones), almacenamiento y formato de datos documentado.
- [ ] **Fase 2, Datos y línea base**: registrar cultivos con recetas fijas (incluida una de tipo Speed Breeding) como referencia.
- [ ] **Fase 3, Primer agente**: exploración guiada (bandits / optimización bayesiana) sobre pocas variables.
- [ ] **Fase 4, RL secuencial**: políticas con memoria temporal (ciclos de estrés/recuperación, ritmos de luz y riego).
- [ ] **Fase 5, Kit replicable**: guías de armado, software empaquetado, validación por terceros.
- [ ] **Fase 6, Comunidad**: repositorio compartido de recetas y resultados entre distintos entornos y climas.

## Decisiones abiertas

Cosas que todavía hay que definir, y donde una opinión o ayuda externa es bienvenida:

- **Especie piloto**: conviene empezar con algo de ciclo corto (lechuga, rúcula, rabanito, microgreens, poroto mung, etc.).
- **Qué se acelera primero**: germinación (rápida de medir) vs. ciclo completo.
- **Sensores espectrales**: cuáles usar (multiespectral, térmica, fluorescencia) y cómo integrarlos y calibrarlos.
- **Almacenamiento y formato de datos**: cuánto se guarda, con qué resolución y frecuencia, y en qué formato abierto.
- **Plataforma de control**: microcontroladores tipo ESP32/Raspberry Pi y dónde corre el entrenamiento.
- **Licencias**: sugerencia inicial, software bajo Apache-2.0 o MIT, hardware bajo CERN-OHL, datos y recetas bajo CC-BY o CC0.

## Límites y honestidad

- Es un proyecto **experimental**. Es posible que muchas recetas descubiertas no sean mejores que las ya conocidas, o que funcionen solo para una especie o un clima.
- Acelerar el crecimiento puede afectar **calidad nutricional, sabor o sanidad** del alimento. Hay que medirlo y no solo la velocidad.
- Los resultados dependen de la variedad, el sustrato y el clima. Por eso la replicación por terceros es central.

## Cómo participar

Todavía es pronto, pero ya se pueden aportar ideas, experiencia agronómica, conocimiento de RL o hardware. Más adelante habrá guía de contribución y formas de pedir un kit.

## Licencia

Por definir (ver *Decisiones abiertas*). La intención es que **todo sea abierto**.

## Reconocimientos

Este proyecto se apoya en la idea de *Speed Breeding* y en el trabajo de las instituciones y personas que la desarrollaron y adaptaron, entre ellas el INTA en Argentina.
