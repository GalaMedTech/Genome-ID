# Arquitectura genética y puntuaciones de riesgo poligénico de la rotura del ligamento cruzado anterior en perros y humanos

| Elemento | Información |
| --- | --- |
| Publicación | Momen M, Kearney HK, Patterson MM, Sample SJ, Zhao Z, Lu Q, Rosa GJM, Muir P. "Cross-species analysis of genetic architecture and polygenic risk scores for non-contact ACL rupture in dogs and humans". *Communications Biology*, 2025;8. [https://doi.org/10.1038/s42003-024-07395-9](https://doi.org/10.1038/s42003-024-07395-9) |
| PMID | 39789146 |
| Especie | Perro (*Canis lupus familiaris*, labrador retriever y rottweiler) y humano (análisis comparativo con estadísticos resumen de GWAS publicados) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Análisis de la arquitectura genética de la rotura del ligamento cruzado anterior (LCA) sin contacto en 1.006 labradores retriever fenotipados como casos o controles (719 de Wisconsin y 287 de Cornell, genotipados con Illumina CanineHD o Thermo Fisher CanineHD): estimación de la heredabilidad por SNP con modelos bayesianos (BayesR y BayesS), heredabilidad regional en 4.753 ventanas genómicas y predicción con puntuaciones de riesgo poligénico (PRS) mediante modelos bayesianos y de aprendizaje automático. La transferibilidad se probó prediciendo rottweilers (n = 108) desde la referencia de labrador y con un entrenamiento multi-ancestría; la parte humana usó estadísticos resumen de un GWAS previo |
| Tamaño de muestra y población | 1.006 labradores retriever y 108 rottweilers; en humanos, estadísticos resumen de GWAS ya publicados (sin datos nuevos) |
| Hallazgo | La heredabilidad por SNP en escala de responsabilidad fue de ≈ 0,52 ± 0,05 (BayesR), con una arquitectura altamente poligénica (miles de variantes de efecto pequeño) y genes y vías de riesgo compartidos entre perro y humano. El PRS en labrador alcanzó un AUC de 0,659 ± 0,068, que cayó a 0,616 ± 0,067 al predecir rottweilers, y mejoró al incorporar rottweilers a la población de entrenamiento |
| Evidencia | Sólida como análisis de arquitectura genética: más de 1.100 perros de dos razas, comparación directa entre especies y prueba explícita de transferencia entre razas; la población canina de referencia es la misma usada por estudios previos del mismo grupo |
| ¿Replicado? | Parcial: la predicción entre razas (labrador → rottweiler) funciona como prueba de transferibilidad y muestra una caída de precisión; no hay replicación del modelo en una cohorte independiente de labradores por otro grupo |
| Criterios de calidad | Sí aplica directamente el marco TRIPOD+AI, PROBAST+AI y STARD-AI. Validación externa: parcial, entre razas dentro del mismo programa de investigación. Riesgo de sesgo: no se reporta evaluación formal PROBAST; la reutilización de la misma población de referencia en varios estudios del grupo limita la independencia de las conclusiones. Transparencia: artículo de acceso abierto con métodos detallados |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Marco computacional para cuantificar la predisposición genómica a la rotura de LCA en perros y, por comparación, en humanos; base para decidir en qué razas un PRS puede funcionar y en cuáles haría falta una población de referencia propia |
| Limitaciones | La precisión del PRS es moderada (AUC ≈ 0,66 en la raza de referencia) y se degrada al cambiar de raza; la población de referencia se comparte con estudios anteriores del mismo grupo; el análisis humano depende de estadísticos resumen ajenos |
| Registros GMT relacionados | Por determinar |
