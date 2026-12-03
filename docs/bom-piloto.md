# BOM de la unidad piloto (borrador)

> Estado: borrador. Los precios son **referencias encontradas por búsqueda web**, no cotizaciones. Casi no se encontraron precios en pesos de tiendas argentinas; verificar siempre en la publicación. Dólar de referencia: ~$1.415–1.540 (datos de mayo de 2026, sin cotización de diciembre).

## Arquitectura

Todo con ESP32, sin Raspberry Pi. Los nodos envían datos por WiFi (MQTT o HTTP) a un servidor (cualquier PC) donde se guardan los datos y se entrena el agente.

| Nodo | Función |
|---|---|
| Nodo de cámara | ESP32-S3 con cámara, sin filtro infrarrojo + filtro (índice tipo NDVI) |
| Nodo de sensores | ESP32 con sensores espectral, térmico, ambiente y humedad |
| Nodo de actuadores | ESP32 con relés o drivers para luz y bomba |
| Servidor | PC o notebook existente: MQTT, base de datos, entrenamiento |

## Sensado óptico

| Componente | Para qué | Referencia de precio encontrada | Notas |
|---|---|---|---|
| **AS7341** (módulo) | Espectro de una hoja (11 canales) | US$ 19,99 (Waveshare) | No encontré tienda argentina. El AS7343 es otro modelo (14 canales). |
| **MLX90640** (32×24) | Mapa térmico de la hoja | US$ 83 (unidad M5Stack, incluye aranceles de EE. UU.). UElectronics (AR) vende variantes de 55° y 110°, sin precio visible | Preferible la de ángulo cerrado (55°) para una sola planta. |
| **ESP32-S3 con cámara** (ej. XIAO ESP32S3 Sense) | Imagen de la planta | US$ 15–19 (Mouser, RobotShop) | Según Seeed, el OV2640 fue descontinuado y la versión actual usa OV3660. Confirmar qué sensor trae el lote. |
| Filtro azul / retiro del filtro IR | Índice tipo NDVI | No buscado | Enfoque tipo Public Lab Infragram. |
| Tarjeta de referencia blanca/gris | Calibración | No buscado | Poner en cada imagen. |

## Agua y sustrato

| Componente | Para qué | Referencia de precio encontrada | Notas |
|---|---|---|---|
| **Sensor capacitivo de humedad de suelo v1.2** | Humedad del sustrato | Listados de ~US$ 47–50 en un revendedor (Latinafy), parecen caros | Evitar sensores resistivos. Buscar precio directo en MercadoLibre AR. |
| Sensor de caudal o conteo de pulsos de la bomba | Agua entregada | No buscado | |
| Sensor de nivel del depósito | Evitar bomba en seco | No buscado | |
| Temperatura del sustrato | Contexto | No buscado | |

## Ambiente

| Componente | Para qué | Referencia de precio encontrada | Notas |
|---|---|---|---|
| **BME280** o **SHT31** | Temperatura y humedad del aire | BME280: AR$ 68.597 (Desertcart AR, junio 2026). UElectronics lista BME280 sin precio visible. SHT31: sin precio argentino | |
| **SCD40 / SCD41** | CO₂ | Sin precio argentino | Opcional al inicio. |
| Medidor de consumo eléctrico | Penalizar energía en la recompensa | No buscado | |
| Luz / PAR | Registrar intensidad y espectro de las luces | No buscado | El AS7341 no es un medidor de PAR calibrado. |

## Actuadores y control

| Componente | Para qué | Referencia de precio encontrada |
|---|---|---|
| Relés / drivers | Luz y bomba | No buscado |
| Bomba de riego | Riego | No buscado |
| Luces LED de cultivo | Iluminación | No buscado |
| ADS1115 | Conversor analógico externo (el ADC2 del ESP32 falla con WiFi) | No buscado |
| ESP32 (nodos de sensores y actuadores) | Control | No buscado |

## Pendiente

- Buscar precios argentinos reales en MercadoLibre, UElectronics, Desertcart y otras tiendas.
- Definir si el cultivo es en sustrato o hidropónico (cambia los sensores de agua).
- Sumar cantidades por unidad y calcular un total con un dólar vigente.

## Fuentes

- [AS7341, Waveshare](https://www.waveshare.com/product/as7341-spectral-color-sensor.htm)
- [MLX90640, UElectronics](https://uelectronics.com/producto/mlx90640-camara-termica-de-matriz-ir-de-32x24/)
- [XIAO ESP32S3 Sense, RobotShop](https://www.robotshop.com/es/products/seeedstudio-xiao-esp32s3-sense-wifi-ble-ov2640-mic-8mb-iot-embedded-ml)
- [Sensor capacitivo v1.2, Deirolab](https://latinafy.com/products/deirolab-analog-capacitive-soil-moisture-sensor-v1-2)
- [BME280, Desertcart AR](https://www.desertcart.com.ar/products/325423799-bme280-3-3v-atmospheric-pressure-sensor-gy-bme280-3-3.md)
