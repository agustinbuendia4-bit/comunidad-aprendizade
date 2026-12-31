# Guide 03: Summarizing Technical Documentation and PDFs with Claude
# Guía 03: Cómo resumir y entender documentación técnica o PDFs con Claude

---

## 🇺🇸 English Guide

Technical manuals, datasheets, academic papers, and long PDFs can be overwhelming—especially when written in dense English. This guide provides a structured workflow to extract key specifications, procedures, and warnings accurately without losing critical details.

### When to use this guide
* Reading hardware datasheets, user manuals, or technical standards.
* Studying dense academic chapters or research papers before an exam or project.
* Extracting step-by-step instructions or troubleshooting tables from long PDFs.

### Copy-Paste Prompt Template
> "I am sharing a technical document/PDF (or an excerpt from it) about **[TOPIC / DEVICE / STANDARD]**.  
> Please analyze it and give me a structured breakdown with four sections:  
> 1. **Executive Summary:** Explain what this document is for in 3–4 plain sentences.  
> 2. **Key Specs & Rules:** List the most important numbers, limits, parameters, or requirements in a clean bullet list or table.  
> 3. **Step-by-Step Actionable Points:** Summarize the main procedure or configuration steps in order.  
> 4. **Critical Warnings / Common Pitfalls:** Highlight any safety notes, exceptions, or easy-to-miss conditions.  
> *Important:* Stick strictly to the text provided. If something isn't mentioned in the document, explicitly state 'Not specified in the text' instead of guessing."

### Example in Action
* **Document:** Datasheet for a microcontroller or sensor module (e.g., voltage limits, pinout, communication protocol).
* **Result:** Claude returns the exact operating voltage range, key pin definitions, wiring steps, and overvoltage warnings—without inventing values.

---

## 🇪🇸 Guía en Español

Los manuales técnicos, hojas de datos (*datasheets*), artículos académicos y PDFs extensos suelen ser difíciles de digerir, especialmente cuando están en inglés técnico. Esta guía ofrece una plantilla para extraer especificaciones, procedimientos y advertencias clave sin perder precisión.

### Cuándo usar esta guía
* Al revisar hojas de datos de componentes, manuales de equipos o normas técnicas.
* Al estudiar capítulos extensos o bibliografía técnica antes de un examen o proyecto.
* Al extraer pasos de instalación, configuración o diagnóstico desde PDFs largos.

### Plantilla de Prompt (Copiar y Pegar)
> "Te comparto un documento técnico / PDF (o un extracto) sobre **[TEMA / DISPOSITIVO / NORMA]**.  
> Por favor, analízalo y entrégame un resumen estructurado en cuatro secciones:  
> 1. **Resumen ejecutivo:** Explica para qué sirve este documento en 3 o 4 oraciones sencillas.  
> 2. **Datos y reglas clave:** Lista los valores, límites, parámetros o requisitos más importantes en viñetas o una tabla clara.  
> 3. **Pasos prácticos en orden:** Resume el procedimiento principal o los pasos de configuración/uso.  
> 4. **Advertencias críticas y errores comunes:** Resalta notas de seguridad, excepciones o detalles fáciles de pasar por alto.  
> *Importante:* Apégate estrictamente al texto que te comparto. Si un dato no aparece en el documento, indica explícitamente 'No especificado en el texto' en lugar de inventarlo."

### Ejemplo rápido
* **Documento:** Hoja de datos de un sensor o componente electrónico (voltaje de operación, pines, protocolo de comunicación).
* **Resultado:** Claude organiza los rangos de voltaje exactos, la función de cada pin, los pasos de conexión y las advertencias de seguridad sin inventar valores.

---

### 💡 Contribution Tip / Consejo para contribuir
Do you use a specific workflow for analyzing schematics, codebases, or long reports? Add your template inside `/guides` or open a **Pull Request** to help other community members save time.
