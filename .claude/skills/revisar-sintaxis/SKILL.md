---
name: revisar-sintaxis
description: Revisa errores de escritura, sintaxis y expresiones válidas que hacen algo distinto de lo esperado en el frontend o el backend.
---

# Revisar sintaxis en contexto

Trabaja sobre los archivos o el flujo indicado. Identifica el lenguaje, su versión y el entorno de ejecución a partir de la configuración del proyecto. En archivos mixtos, distingue las reglas de la plantilla, los estilos y el código ejecutable.

1. Ejecuta las comprobaciones pertinentes ya configuradas (analizador de sintaxis, tipos o lint) sin corrección automática. Si no están disponibles, continúa por inspección e indica esa limitación.
2. Contrasta identificadores, importaciones, rutas y claves con sus definiciones y usos. Por ejemplo, si el carrito lee `cantitad`, comprueba qué campo entrega la API antes de sugerir `cantidad`. No renombres un campo público solo porque parece mal escrito.
3. Revisa también lo que el analizador acepta: ¿el operador, la condición o la llamada asíncrona producen el resultado que espera quien usa el bloque? Usa el contrato, una prueba o un caso de entrada concreto para explicar la diferencia. No clasifiques preferencias de formato como errores.

Por cada hallazgo, indica archivo y línea, categoría (escritura, sintaxis o uso contextual), consecuencia, corrección mínima y cómo comprobarla. Si no hay hallazgos, especifica qué revisaste y qué comprobaciones pasaron; no garantices la ausencia de errores.
