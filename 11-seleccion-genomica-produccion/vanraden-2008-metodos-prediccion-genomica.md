# Métodos eficientes para calcular predicciones genómicas

| Elemento | Información |
| --- | --- |
| Publicación | VanRaden PM. "Efficient methods to compute genomic predictions". *Journal of Dairy Science*, 2008;91(11):4414–4423. [https://doi.org/10.3168/jds.2007-0980](https://doi.org/10.3168/jds.2007-0980) |
| PMID | 18946147 |
| Especie | Bovino lechero (*Bos taurus*), modelo desarrollado con datos simulados a escala de la población Holstein |
| Tema | Selección genómica en animales de producción |
| Metodología | Desarrollo de algoritmos y programas para estimar miles de efectos de marcadores a la vez y aumentar la confiabilidad de los valores de cría estimados: (1) iteración sobre efectos de alelos individuales y suma entre loci, (2) índice de selección con matriz de relaciones genómicas y (3) ecuaciones de modelo mixto con la inversa de la matriz de relaciones genómicas; probados con datos simulados de 2.967 toros y 50.000 marcadores en 30 cromosomas, más predicciones no lineales por regresión sobre desviaciones de marcadores |
| Hallazgo | Los tres métodos lineales son equivalentes y computacionalmente viables (el tiempo de cálculo crece linealmente con el número de genotipos; menos de 1 día por rasgo). La confiabilidad del mérito neto predicho para toros jóvenes fue del 63% con información genómica frente al 32% con la matriz de relaciones tradicional, y subió a ~66% con el modelo no lineal. La información de genotipado equivalía aproximadamente a 20 hijas con registros fenotípicos por toro |
| Evidencia | Sólida como desarrollo metodológico: métodos derivados formalmente y verificados en simulación a escala realista (2.967 toros, 50.000 marcadores). El propio autor advierte de que las ganancias reales pueden diferir porque la simulación no modeló el desequilibrio de ligamiento de la población base ni la selección en generaciones posteriores |
| Tamaño de muestra y población | Datos simulados: 2.967 toros y 50.000 marcadores distribuidos en 30 cromosomas; sin animales reales |
| Criterios de calidad | Aplican por principios (modelo de predicción anterior a TRIPOD+AI/PROBAST+AI/STARD-AI): reporta validación en datos simulados independientes del ajuste y compara contra el método tradicional (promedio por pedigrí); la evaluación de riesgo de sesgo formal no se reporta y la validación con datos reales llegó en el estudio companion de 2009. Reporte transparente y reproducible: algoritmos y tiempos de cómputo descritos |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| ¿Replicado? | Sí: los métodos se aplicaron de inmediato a datos reales de Holstein norteamericano en VanRaden et al. 2009 (https://doi.org/10.3168/jds.2008-1514) y se convirtieron en la base del sistema oficial de evaluación genómica del USDA descrito por Wiggans et al. 2017 (https://doi.org/10.1146/annurev-animal-021815-111422) |
| Aplicación | Hizo computacionalmente posible la evaluación genómica rutinaria en bovino lechero: cálculo de valores genómicos de cría para miles de animales y decenas de rasgos en producción |
| Limitaciones | Validado solo en simulación; la equivalencia entre métodos supone efectos de marcadores con distribución normal en el modelo lineal, y el modelo no lineal solo añadió ~3 puntos de confiabilidad. Las cifras de confiabilidad (63–66%) corresponden a mérito neto en toros jóvenes dentro de la simulación, no a rasgos ni poblaciones concretos |
| Registros GMT relacionados | Por determinar (estudio de métodos de cálculo; no respalda una variante concreta del catálogo) |
