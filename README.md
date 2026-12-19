# Analista_INE

> status: En progreso

**Analista de datos con IA sobre las estadísticas oficiales de España (INE).** 
giy
Haz una pregunta en lenguaje natural, como "¿cuánto subió el IPC de alimentos el último año?", y el asistente encuentra la serie correcta del INE, comprueba que sigue actualizándose y responde con el dato y la cita de su fuente.

### ¿Qué problema resuelve?

El INE publica cientos de miles de series, y muchas se llaman casi igual. Algunas dejaron de actualizarse hace años, pero siguen apareciendo como si fueran actuales. Un asistente que solo busca por nombre puede darte un dato antiguo o de la serie equivocada. Este proyecto se centra en evitarlo:

- **Desambiguación:** distingue git entre series con nombres parecidos y elige la adecuada para la pregunta.
- **Vigencia:** detecta las series que ya no se actualizan y avisa antes de usarlas.
- **Trazabilidad:** cada respuesta incluye la serie, el periodo y el enlace a la fuente.
- **Evaluación:** se mide con un banco de preguntas de referencia, no solo con ejemplos sueltos.

> Estado: en desarrollo (fase 0, configuración inicial).

## Fuente de los datos

Este proyecto utiliza datos estadísticos del **Instituto Nacional de Estadística (INE)**, obtenidos a través de su [API pública](https://www.ine.es/dyngs/DataLab/manual.html?cid=45).

- **Fuente:** INE – Instituto Nacional de Estadística, [www.ine.es](https://www.ine.es)
- **Licencia:** datos reutilizados según las condiciones de datos abiertos del INE ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es))
- Los datos pueden haber sido transformados (filtrados, agregados o reformateados) por este proyecto.
- Este proyecto es independiente y no está avalado ni vinculado al INE.

