# Ensamble de perceptrón multicapa y random forest con interpretabilidad SHAP para predecir el consumo residual de alimento en bovino

| Elemento | Información |
| --- | --- |
| Publicación | Ong EJK, Mooney MH, Rezwan FI, Wang H, Shirali M. "Integrating multi-layer perceptron and random forest in an ensemble framework for improved genomic prediction accuracy and SHAP-derived interpretability of residual feed intake in cattle". *Journal of Animal Science and Biotechnology*, 2026;17:160. [https://doi.org/10.1186/s40104-026-01476-x](https://doi.org/10.1186/s40104-026-01476-x) |
| PMID | 42568092 |
| Especie | Bovino (*Bos taurus*, Holstein del Reino Unido) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Predicción genómica del consumo residual de alimento (RFI, indicador de eficiencia alimentaria) en 220 vacas Holstein británicas genotipadas con el chip BovineSNP50 v3 (47.446 SNP tras control de calidad) y fenotipadas para RFI entre 1996 y 2023. Se compararon random forest (RF), perceptrón multicapa (MLP), un ensamble de ambos y gBLUP, y se aplicó SHAP (SHapley Additive exPlanations) para interpretar la importancia de cada SNP en los modelos de aprendizaje automático |
| Tamaño de muestra y población | 220 vacas Holstein del Reino Unido; fenotipos de RFI acumulados durante 27 años (1996–2023) |
| Hallazgo | El ensamble RF+MLP logró el mejor rendimiento (R² = 0,39; RMSE = 0,086); RF fue más estable que gBLUP y MLP mostró mayor varianza entre ejecuciones. El análisis SHAP identificó arquitecturas parcialmente distintas por modelo, con 9 SNP y 32 genes en consenso (entre ellos ACOD1 y CNTNAP2). Los propios autores presentan las redes génicas resultantes como exploratorias y pendientes de validación en cohortes mayores |
| Evidencia | Débil-moderada: comparación de métodos bien documentada y con interpretación de variables, pero la muestra (220 animales) es muy pequeña para predicción genómica y no hay validación externa |
| ¿Replicado? | No: sin validación externa ni replicación en otra cohorte; los autores piden explícitamente validación en cohortes más grandes |
| Criterios de calidad | Sí aplica directamente el marco TRIPOD+AI, PROBAST+AI y STARD-AI. Validación externa: no reportada. Riesgo de sesgo: alto por tamaño muestral y por fenotipos recogidos a lo largo de 27 años con posibles cambios de manejo y medición; no se reporta evaluación formal PROBAST. Transparencia: artículo de acceso abierto; el uso de SHAP hace auditables las variables que usa cada modelo |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Ejemplo de cómo añadir interpretabilidad (SHAP) a la predicción genómica con aprendizaje automático: además de predecir, permite señalar SNP y genes candidatos para validación experimental en eficiencia alimentaria |
| Limitaciones | Muestra muy pequeña (220 vacas) para un rasgo complejo; heterogeneidad temporal de los fenotipos; los genes candidatos son hipótesis generadas por el modelo, no hallazgos confirmados |
| Registros GMT relacionados | Por determinar |
