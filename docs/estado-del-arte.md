# Estado del arte y proyectos relacionados

Mapa de lo que ya existe alrededor de open-sbrl: antecedentes, piezas que se pueden reutilizar y referencias para ubicar qué aporta este proyecto.

> Cómo leerlo: la información sale de búsquedas web hechas en diciembre de 2026, sin revisar cada repositorio o sitio en profundidad. Lo que viene de memoria y no se verificó está marcado como **(no verificado)**. Los precios son referencias, no cotizaciones.

## 1. Resumen

| Categoría | Ejemplos | Abierto | Sensado espectral | Agente que explora recetas |
|---|---|---|---|---|
| Técnicas de cultivo acelerado | Speed Breeding, seed priming | n/a | No | No |
| IA en invernaderos | Autonomous Greenhouse Challenge | No (equipos propios) | No | Sí, pero sobre recetas de clima |
| Recetas abiertas | OpenAg (MIT, cerrado en 2020) | Sí | No | No |
| Robots de huerta abiertos | FarmBot | Sí | No | No |
| Control abierto de cultivo en interior | Mycodo, Pigrow, FruxePi, otros | Sí | No | No |
| Kits comerciales de consumo | Gardyn, Click & Grow, AeroGarden, Plantcube | No | No | No |

**Lo que no se encontró:** un sistema que combine hardware y software abiertos, sensado espectral y térmico por planta, un agente que explore recetas dinámicas y un registro de datos pensado para estudio posterior. La búsqueda no fue exhaustiva; las correcciones son bienvenidas.

## 2. Técnicas y conceptos

- **Speed Breeding:** ciclos de cultivo acelerados con fotoperíodos largos (~22 h de luz), temperatura y riego controlados. Usado en investigación de mejoramiento genético, incluso por el INTA en Argentina. Fuente de los datos sobre la NASA y las generaciones por año: memoria **(no verificado)**.
- **Seed priming:** hidratar la semilla de forma controlada sin que germine, a veces secarla de nuevo, para que germine más rápido y parejo. Existen variantes con ciclos de hidratación-deshidratación **(no verificado en detalle)**.
- **Drought priming, riego deficitario regulado, humedecer-secar alternado:** manejo del estrés hídrico estudiado sobre todo para tolerancia, uniformidad y eficiencia hídrica, no para minimizar el tiempo de ciclo **(no verificado en detalle)**.

## 3. IA en invernaderos

**Autonomous Greenhouse Challenge (Wageningen).** Competencias en las que equipos controlan invernaderos a distancia con sus propios algoritmos.
- 2018 (pepino): resultados mixtos.
- 2019-2020 (tomate cherry): cinco equipos con IA contra un cultivador de referencia; todos los equipos con IA lo superaron. Ganó el equipo Automatoes.
- Cuarta edición (2024, tomate enano): ganó el equipo IDEAS.
- No se encontraron cifras de rendimiento de la edición 2019-2020.

Fuentes: [WUR, 2019-2020](https://wur.nl/en/news-wur/Show/Artificial-intelligence-beats-grower-in-Autonomous-Greenhouse-Challenge-20192020.htm) · [WUR, cuarta edición](https://www.wur.nl/en/research-results/research-institutes/plant-research/show-wpr/winner-of-the-4th-autonomous-greenhouse-challenge-announced.htm)

## 4. Proyectos abiertos

### OpenAg / Personal Food Computer (MIT)
- Dispositivo de mesa con control de clima. Registraba las condiciones de cada cultivo como "recetas climáticas" compartibles. Hardware y software abiertos.
- La iniciativa se cerró en 2020 en medio de una polémica. Los diseños siguen documentados; no se confirmó si el repositorio de recetas sigue en línea.
- Fuentes: [MIT Media Lab](https://media.mit.edu/projects/personal-food-computer/overview) · [Cierre, Hackaday](https://hackaday.com/2020/05/21/open-agriculture-initiative-shuttered-amid-scandal) · [Wikipedia](https://en.wikipedia.org/wiki/Open_Agriculture_Initiative)

### FarmBot
- Robot cartesiano de huerta con cámara, riego y siembra automáticos. Se describe como 100 % open source con API abierta.
- Estado (resumen 2025 de la empresa): balance sólido para 2026, ventas crecientes de Genesis, actualizaciones de software en enero y marzo de 2026, Genesis v1.9 en preventa. La línea Express (más barata) está en pausa desde mayo de 2024.
- Orientado a huerta, no a exploración de recetas ni a sensado espectral.
- **Precios (referencias, no vigentes):** Genesis XL v1.6 a US$ 4.395 en oferta; Express v1.1 US$ 1.395; Express XL v1.1 US$ 1.595. Para v1.8 y posteriores solo hay descuentos, sin precio de lista.
- **BOM de v1.8:** US$ 2.889 (Genesis, 745 piezas) y US$ 3.323 (Genesis XL, 824 piezas). FarmBot estima +20 % para quien compra por su cuenta, sin contar aranceles. Convertido al dólar de mayo de 2026 ($1.415–1.540): unos ARS 4,9–5,3 millones (Genesis) y 5,6–6,1 millones (XL), antes de sobrecostos locales.
- Fuentes: [Resumen 2025](https://meta.farm.bot/v2026/farmbot/company-history/2025) · [BOM v1.8](https://genesis.farm.bot/v1.8/bom) · [Blog](https://farm.bot/blogs/news)

### Mycodo
- Sistema de monitoreo y control ambiental para Raspberry Pi. Maneja sensores, relés, PWM y lógica tipo PID desde el navegador. Licencia GPLv3.
- Última versión vista: mediados de 2025 (revisar actividad en GitHub).
- Fuentes: [GitHub](https://github.com/kizniche/Mycodo) · [Hackaday](https://hackaday.io/project/11997-mycodo-environmental-regulation-system)

### Otros proyectos de cajas de cultivo con Raspberry Pi o Arduino
No se vio actividad de 2026 en estos repositorios; hay que mirar su historial antes de depender de ellos.

| Proyecto | Qué hace |
|---|---|
| [Pigrow](https://www.github.com/Dmchale92/Pigrow) | Monitorea, registra y controla un espacio de cultivo. GPL-3.0 |
| [FruxePi](https://github.com/FLAHA/FruxePi) | Luz, ventilación, riego y cámara |
| [Kindbot](https://www.github.com/smellslikeml/kindbot) | Cámara montada en el espacio de cultivo |
| [Gardenia](https://github.com/lowlighter/gardenia) | Cámara, historial y gestión de usuarios |
| [Internet of Seeds](https://github.com/pimoroni/internet-of-seeds) | Sistema hidropónico con cámara que registra sensores e imágenes |
| [Growlab](https://github.com/amouchere/growlab-project) | Timelapse con cámara de Raspberry Pi |
| [Gbox420](https://github.com/growboxguy/Gbox420) | Control con Arduino (luces, ventilación, registro); sin cámara según los resultados |
| [AgroPi](https://github.com/krogk/AgroPi) | Menciona entrenar una red neuronal; última nota de planificación de 2021 |

## 5. Kits comerciales de consumo

Cerrados, con recetas definidas por el fabricante. Los precios son de reseñas y ofertas de 2026, no de listas oficiales.

| Producto | Qué es | Precio encontrado |
|---|---|---|
| **Gardyn Home 4** | Torre vertical de hasta 30 plantas. Funciones de IA con suscripción mensual | Lista US$ 899; en oferta entre US$ 674 y 765 |
| **Click & Grow Smart Garden 3** | Mini jardín de 3 plantas | US$ 125 (Sur La Table); 92–100 € en Europa |
| **Click & Grow Smart Garden 9** | 9 plantas | Unos US$ 250 |
| **Click & Grow 25 / 27** | Modelos grandes | Unos US$ 730 (el 25); 850–1.000 € |
| **AeroGarden Harvest** | Hidropónico de 6 cápsulas | US$ 50–77 en oferta; US$ 80–110 normalmente |
| **AeroGarden Harvest Elite 360** | Versión más completa | Unos US$ 106 en oferta (antes US$ 180), agotado en esa tienda |
| **Agrilution Plantcube (Miele)** | Armario de cultivo | Unos 2.900–3.000 € el modelo de cocina; el Plantcube Living, menos de 1.000 €. Datos antiguos |

Fuentes: [Gardyn, Bob Vila](https://www.bobvila.com/reviews/gardyn-home-4-april-2026/) · [Gardyn en Best Buy](https://www.bestbuy.com/product/gardyn-home-4-0-vertical-indoor-hydroponics-growing-system-kit-with-led-grow-lights-and-30-non-gmo-plants-herbs-vegetables-white/J3R8KGVCPF) · [Click & Grow, Sur La Table](https://www.surlatable.com/product/click-and-grow-smart-garden-3/7474836) · [Click & Grow, The Gadgeteer](https://www.the-gadgeteer.com/2026/06/11/best-smart-garden-gadgets-2026/) · [AeroGarden, 9to5Toys](https://9to5toys.com/2026/10/09/aerogarden-harvest-lite-indoor-hydroponic-system/) · [AeroGarden, Scotts](https://scottsmiraclegro.com/en-us/aerogarden-harvest.html) · [Plantcube](https://desktopmode.pages.dev/post/miele-and-agrilution-bring-vertical-farming-tech-to-europes-kitchens-w4r45)

## 6. Plataformas de fenotipado y sensado óptico

- **Plataformas de investigación** (Phenospex, LemnaTec y similares): cámaras multiespectrales, térmicas y de fluorescencia sobre plantas individuales, para laboratorio y de precio alto **(no verificado)**.
- **Detección de estrés y enfermedades con imagen espectral:** área muy estudiada. Una búsqueda de figuras con licencia abierta no encontró imágenes de hojas sanas e infectadas con cámara espectral; solo gráficos de espectros y curvas.

## 7. Qué se puede reutilizar y qué aporta open-sbrl

**Reutilizable:**
- Mycodo y Pigrow como base para control y registro, en vez de reescribir todo.
- La BOM de FarmBot como referencia de costos y de estructura abierta.
- La idea de "recetas" de OpenAg, con una mejor gestión del proyecto.

**Lo que busca aportar open-sbrl:**
1. Hardware y software abiertos.
2. Sensado espectral, térmico y RGB por planta.
3. Un agente que explore recetas dinámicas de forma automática.
4. Un registro de datos pensado para estudio posterior, con alertas aprendidas.

**Expectativas realistas:** la fotosíntesis tiene un techo, y las mejoras podrían ser modestas. Aun así queda un sistema de cultivo automatizado y abierto que la comunidad puede adaptar.
