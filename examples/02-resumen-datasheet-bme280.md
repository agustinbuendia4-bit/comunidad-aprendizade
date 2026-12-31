# Example 02: Applying Guide 03 (Summarizing a Sensor Datasheet)
# Ejemplo 02: Aplicando la Guía 03 (Resumiendo la hoja de datos de un sensor)

---

## 🇺🇸 English Version

This example demonstrates how a maker or student uses **[Guide 03](../guides/03-resumir-documentacion-pdfs.md)** to quickly extract key operating limits and wiring rules from a dense technical datasheet (the Bosch **BME280** environmental sensor) without guessing values.

### 1. The Prompt Sent to Claude
> "I am sharing a technical document/PDF excerpt about the **BME280 temperature, humidity, and pressure sensor**.  
> Please analyze it and give me a structured breakdown with four sections:  
> 1. **Executive Summary:** Explain what this document is for in 3–4 plain sentences.  
> 2. **Key Specs & Rules:** List the most important numbers, limits, parameters, or requirements in a clean bullet list or table.  
> 3. **Step-by-Step Actionable Points:** Summarize the main procedure or configuration steps in order.  
> 4. **Critical Warnings / Common Pitfalls:** Highlight any safety notes, exceptions, or easy-to-miss conditions.  
> *Important:* Stick strictly to the text provided. If something isn't mentioned in the document, explicitly state 'Not specified in the text' instead of guessing."

### 2. Claude's Structured Summary

#### Executive Summary
The BME280 is a compact digital sensor designed to measure relative humidity, barometric pressure, and ambient temperature in a single package. It is intended for low-power mobile and embedded applications using either I2C or SPI communication.

#### Key Specs & Rules
| Parameter | Value / Limit |
| :--- | :--- |
| **Supply Voltage ($V_{DD}$)** | 1.71 V to 3.6 V (typically 3.3 V) |
| **Interface Voltage ($V_{DDIO}$)** | 1.2 V to 3.6 V |
| **Communication** | I2C (up to 3.4 MHz) and SPI (up to 10 MHz) |
| **Operating Temperature** | -40 °C to +85 °C |
| **Waterproofing Rating** | *Not specified in the text* |

#### Step-by-Step Actionable Points
1. Connect $V_{DD}$ and $V_{DDIO}$ to a regulated 3.3 V rail (do not connect bare chip pins directly to 5 V).
2. Select the interface: pull `CSB` high for **I2C** mode, or use `CSB` as chip select for **SPI** mode.
3. Read the factory calibration registers before calculating real temperature, humidity, or pressure values.

#### Critical Warnings / Common Pitfalls
* **Absolute maximum voltage:** Exceeding **4.25 V** on the bare sensor pins can permanently damage the device.
* **Self-heating:** Leaving the sensor in continuous *Normal mode* at high sampling rates can slightly raise the temperature reading; use *Forced mode* for intermittent environmental logging.

---

## 🇪🇸 Versión en Español

Este ejemplo muestra cómo un estudiante o entusiasta de la electrónica utiliza la **[Guía 03](../guides/03-resumir-documentacion-pdfs.md)** para extraer rápidamente los límites de operación y reglas de conexión de una hoja de datos técnica (el sensor ambiental Bosch **BME280**) sin inventar valores.

### 1. El Prompt enviado a Claude
> "Te comparto un extracto de la hoja de datos técnica sobre el **sensor de temperatura, humedad y presión BME280**.  
> Por favor, analízalo y entrégame un resumen estructurado en cuatro secciones:  
> 1. **Resumen ejecutivo:** Explica para qué sirve este documento en 3 o 4 oraciones sencillas.  
> 2. **Datos y reglas clave:** Lista los valores, límites, parámetros o requisitos más importantes en viñetas o una tabla clara.  
> 3. **Pasos prácticos en orden:** Resume el procedimiento principal o los pasos de configuración/uso.  
> 4. **Advertencias críticas y errores comunes:** Resalta notas de seguridad, excepciones o detalles fáciles de pasar por alto.  
> *Importante:* Apégate estrictamente al texto que te comparto. Si un dato no aparece en el documento, indica explícitamente 'No especificado en el texto' en lugar de inventarlo."

### 2. Resumen estructurado de Claude

#### Resumen ejecutivo
El BME280 es un sensor digital compacto diseñado para medir humedad relativa, presión barométrica y temperatura ambiente en un solo integrado. Está pensado para aplicaciones portátiles y sistemas embebidos de bajo consumo mediante comunicación I2C o SPI.

#### Datos y reglas clave
| Parámetro | Valor / Límite |
| :--- | :--- |
| **Voltaje de alimentación ($V_{DD}$)** | 1.71 V a 3.6 V (típico 3.3 V) |
| **Voltaje de interfaz ($V_{DDIO}$)** | 1.2 V a 3.6 V |
| **Comunicación** | I2C (hasta 3.4 MHz) y SPI (hasta 10 MHz) |
| **Temperatura de operación** | -40 °C a +85 °C |
| **Grado de impermeabilidad** | *No especificado en el texto* |

#### Pasos prácticos en orden
1. Conecta $V_{DD}$ y $V_{DDIO}$ a una línea regulada de 3.3 V (no conectes los pines del chip desnudo directamente a 5 V).
2. Selecciona la interfaz: mantén `CSB` en nivel alto para modo **I2C**, o úsalo como selector de chip para modo **SPI**.
3. Lee los registros de calibración de fábrica antes de calcular los valores reales de temperatura, humedad o presión.

#### Advertencias críticas y errores comunes
* **Voltaje máximo absoluto:** Superar **4.25 V** en los pines del sensor desnudo puede dañarlo de forma permanente.
* **Autocalentamiento:** Dejar el sensor en modo continuo (*Normal mode*) con una tasa de muestreo alta puede elevar ligeramente la lectura de temperatura; usa *Forced mode* para registros intermitentes.
