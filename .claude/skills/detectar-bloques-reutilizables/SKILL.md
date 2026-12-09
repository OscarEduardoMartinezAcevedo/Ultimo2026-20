---
name: detectar-bloques-reutilizables
description: Identifica secuencias repetidas en el frontend o el backend y recomienda cuándo extraer una función o componente reutilizable sin cambiar el comportamiento.
---

# Detectar bloques reutilizables

Busca la misma operación en dos o más lugares del alcance solicitado, aunque los nombres y la forma del código difieran. Lee los sitios de llamada: una coincidencia textual no basta para recomendar una extracción.

1. Describe qué regla comparten los bloques y compara sus entradas, salidas, redondeo, orden de efectos y manejo de errores según corresponda. Por ejemplo, antes de unificar dos cálculos de subtotal, comprueba si ambos aplican el descuento antes de redondear.
2. Busca una implementación existente que ya satisfaga ese contrato. Si no existe, propone el bloque más pequeño que represente la regla común y deja las diferencias en los llamadores. Distingue la estimación que muestra el carrito del precio que debe verificar el servidor: compartir un cálculo no sustituye esa verificación.
3. Recomienda la extracción solo si facilita mantener la misma regla. Si requiere banderas para comportamientos distintos o acopla capas que cambian por motivos diferentes, explica por qué conviene mantenerlas separadas.

Presenta cada candidato con las ubicaciones concretas, la secuencia común, la firma o interfaz propuesta, dónde viviría y un caso de prueba que conservaría el comportamiento de los llamadores. Si no hay candidatos útiles, dilo en lugar de inventar una abstracción. Propón los cambios sin aplicarlos salvo que se pida implementarlos.
