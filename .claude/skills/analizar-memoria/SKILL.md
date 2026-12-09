---
name: analizar-memoria
description: Analiza el uso de memoria entre ejecuciones de un flujo del frontend o backend, señala datos sin uso o retenidos demasiado tiempo y propone cómo liberarlos o acotarlos.
---

# Analizar memoria entre ejecuciones

Define un ciclo con inicio y fin observables, como abrir y cerrar el menú o atender una consulta al catálogo. Sigue los datos desde su creación hasta su último uso: identifica qué referencia los mantiene vivos y cuándo debería desaparecer, incluso al cancelar la operación o si ocurre un error.

- En el cliente, comprueba si al salir de una vista quedan suscripciones, temporizadores o imágenes vinculados a ella. En el servidor, distingue el estado de una petición de colecciones y cachés compartidas. Busca también datos cargados o copiados que ningún consumidor llega a usar.
- Si el flujo se puede reproducir localmente, toma una referencia tras el calentamiento, repite el mismo ciclo con carga comparable y mide al final de cada tanda, una vez concluido el trabajo pendiente. Registra la carga, el número de ciclos y la métrica disponible: objetos vivos, bytes retenidos o entradas de una colección. Usa perfiles de memoria para identificar quién conserva los objetos cuando sea posible.
- Distingue un pico transitorio, una caché acotada que se estabiliza y una retención que crece con cada ciclo. Una lectura alta de memoria del proceso no demuestra por sí sola una fuga. Si solo puedes leer el código, señala el riesgo como hipótesis y describe la medición que lo confirmaría; no inventes cifras.

Notifica cada hallazgo con ubicación, dato afectado, último uso necesario, causa de la retención y evidencia. Propón una solución vinculada a la causa, como cancelar la suscripción al salir, limitar una caché o cargar solo los campos consumidos. Explica cómo repetir el ciclo para comprobar que la retención desaparece sin descartar información aún necesaria. Si no observaste retención innecesaria, indica el alcance de esa conclusión.
