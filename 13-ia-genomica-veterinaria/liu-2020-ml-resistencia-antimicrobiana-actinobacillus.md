# Modelos de aprendizaje automático para predecir la resistencia antimicrobiana de *Actinobacillus pleuropneumoniae* desde genomas completos

| Elemento | Información |
| --- | --- |
| Publicación | Liu Z, Deng D, Lu H, Sun J, Lv L, Li S, Peng G, Ma X, Li J, Li Z, Rong T, Wang G. "Evaluation of Machine Learning Models for Predicting Antimicrobial Resistance of Actinobacillus pleuropneumoniae From Whole Genome Sequences". *Frontiers in Microbiology*, 2020;11:48. [https://doi.org/10.3389/fmicb.2020.00048](https://doi.org/10.3389/fmicb.2020.00048) |
| PMID | 32117101 |
| Especie | Cerdo (patógeno respiratorio porcino: *Actinobacillus pleuropneumoniae*) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Predicción del fenotipo de resistencia a cinco antimicrobianos (tetraciclina, ampicilina, sulfisoxazol, trimetoprim y enrofloxacino) desde la secuenciación completa del genoma de 96 aislados de *A. pleuropneumoniae* (datos públicos del European Nucleotide Archive, estudio PRJEB2343, con sus fenotipos publicados). Se entrenaron dos modelos: una máquina de vectores de soporte (SVM) con conteos de k-meros compartidos entre cada genoma y genes de referencia de resistencia, y una máquina de cobertura de conjuntos (SCM) que construye reglas booleanas con el conjunto más conciso de k-meros; los hiperparámetros se eligieron con validación cruzada de 5 pliegues |
| Tamaño de muestra y población | 96 aislados bacterianos con genoma completo y fenotipo de resistencia a 5 fármacos (resistentes: 58 a tetraciclina, 19 a ampicilina, 46 a sulfisoxazol, 16 a trimetoprim y solo 6 a enrofloxacino) |
| Hallazgo | Las precisiones de entrenamiento (validación cruzada) y de prueba de SVM y SCM superaron el 90% para los cinco fármacos, con independencia del mecanismo de resistencia (genes adquiridos o mutaciones puntuales cromosómicas), y la correlación entre fenotipo y predicción fue significativa (p < 0,01) en ambos modelos |
| Evidencia | Moderada-baja: método claro y resultados consistentes en dos algoritmos distintos, pero con solo 96 aislados, clases muy desbalanceadas en algunos fármacos y sin conjunto de prueba de otra procedencia |
| ¿Replicado? | No: la evaluación usa una partición interna de un único conjunto de datos ya publicado; no hay validación en aislados nuevos ni en otro laboratorio |
| Criterios de calidad | Aplica el marco por analogía (es un modelo de predicción diagnóstica evaluable con TRIPOD+AI y STARD-AI). Validación externa: no reportada. Riesgo de sesgo: no se reporta evaluación formal; el desbalance extremo de clases (6 resistentes a enrofloxacino) puede inflar la precisión aparente en ese fármaco. Transparencia: artículo de acceso abierto con datos de origen público identificados |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Herramienta potencial de vigilancia de la resistencia antimicrobiana y de apoyo al diagnóstico veterinario en porcino: predecir la sensibilidad de un aislado desde su genoma sin esperar al antibiograma fenotípico |
| Limitaciones | Muestra pequeña y de un solo estudio previo; sin validación prospectiva; el rendimiento con aislados de otras regiones o linajes no está demostrado |
| Registros GMT relacionados | Por determinar |
