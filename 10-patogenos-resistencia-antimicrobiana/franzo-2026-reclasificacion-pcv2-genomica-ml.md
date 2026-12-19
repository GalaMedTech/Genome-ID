# Reevaluación de la clasificación del circovirus porcino 2 (PCV2) con genómica a gran escala y aprendizaje automático

| Elemento | Información |
| --- | --- |
| Publicación | Franzo G, Segalés J. "Reassessing PCV2 classification through large-scale genomics and machine learning: old genotypes, new tools". *Frontiers in Veterinary Science*, 2026 (publicado el 18 de diciembre de 2026). [https://doi.org/10.3389/fvets.2026.2032322](https://doi.org/10.3389/fvets.2026.2032322) |
| PMID | sin PMID |
| Especie | Cerdo (circovirus porcino 2, PCV2) |
| Tema | Genotipificación de patógenos y resistencia antimicrobiana |
| Metodología | Análisis de 10.696 secuencias ORF2 públicas curadas (alineamiento por codones, cribado de recombinación, distancias genéticas con ventana deslizante) y clasificador automático Random Forest sobre frecuencias de 6-meros de nucleótidos |
| Hallazgo | Los ocho genotipos previos (PCV2a–PCV2h) se mantienen identificables; PCV2d es el más representado, seguido de PCV2b y PCV2a, y PCV2c/PCV2e muestran distribuciones geográficas distintivas. La diversidad dentro de genotipo se mantuvo por debajo del umbral de distancia p del 13 %, pero la separación entre genotipos es menos nítida por cepas intermedias y posibles recombinantes; una depuración conservadora retiró 1.157 secuencias anómalas. El clasificador de aprendizaje automático logró un rendimiento casi perfecto en validación cruzada repetida y clasificó correctamente todo el conjunto de prueba independiente, con tolerancia a menor calidad de secuencia y a la divergencia esperada en 10 años de evolución simulada |
| Evidencia | Conjunto de referencia muy grande y curado, con validación cruzada repetida y conjunto de prueba independiente para el clasificador; depende de secuencias públicas de calidad heterogénea |
| Tamaño de muestra y población | 10.696 secuencias ORF2 de PCV2 de bases públicas (depuradas de recombinantes) |
| ¿Replicado? | Parcial: el clasificador se validó en un conjunto independiente de secuencias, no en una cohorte clínica nueva |
| Criterios de calidad | Es un modelo de aprendizaje automático: reporta validación cruzada repetida y un conjunto de prueba independiente (validación externa de secuencias), con análisis de robustez ante calidad reducida y divergencia simulada. Marco TRIPOD+AI/PROBAST+AI: riesgo de sesgo formal, no reportado; transparencia del reporte: alta en métodos y datos (secuencias públicas) |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Genotipificación automática y estandarizada de PCV2 para vigilancia epidemiológica porcina; también es un estudio de IA aplicada (tema 13) archivado aquí por su objeto de genotipificación |
| Limitaciones | La clasificación sigue apoyándose en ORF2 y en el marco de ocho genotipos; las cepas intermedias y recombinantes limitan la separación entre genotipos |
| Registros GMT relacionados | Por determinar |
