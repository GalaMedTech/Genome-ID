# Predicción del potencial zoonótico de *Streptococcus suis* con pan-GWAS y aprendizaje automático

| Elemento | Información |
| --- | --- |
| Publicación | Feng X, Hu B, Miao Z, Yan F, Shang Y, Chen S, Yang H, Long J, Duan G. "Predicting zoonotic potential of *Streptococcus suis* using pan-GWAS-based machine learning". *Virulence*, 2026. [https://doi.org/10.1080/21505594.2026.2774556](https://doi.org/10.1080/21505594.2026.2774556) |
| PMID | 43133908 |
| Especie | Cerdo y humano (zoonosis); bacteria: *Streptococcus suis* |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Pangenoma y estudio de asociación de genoma completo (pan-GWAS) sobre genomas de *S. suis* de origen porcino y humano; selección de variables en dos etapas combinando GWAS con ingeniería de características (LASSO y XGBoost); modelo de aprendizaje automático Random Forest entrenado con los genes asociados a especificidad de hospedador; interpretación del modelo con valores SHAP; comprobación de generalización con los aislados de los brotes de China |
| Hallazgo | El cribado identificó 133 genes significativos asociados a la especificidad de hospedador. El modelo Random Forest construido con esos genes alcanzó un AUC de 0,94 para predecir el potencial zoonótico. El 17,75 % de los genomas porcinos del serotipo 2 obtuvo una puntuación de riesgo >0,5, y los aislados de los brotes chinos se predijeron con riesgo zoonótico relativamente alto, en apoyo de la generalización del modelo. El análisis SHAP señaló como principal contribuyente al gen group_3407, anotado como *prmC* (regulación epigenética), con efectos divergentes según la cepa |
| Evidencia | Sólida como modelo genómico predictivo: conjunto grande de genomas de ambos hospedadores, selección de características por dos métodos independientes y comprobación sobre aislados de brotes reales; DOI verificado en Crossref (registro completo y coincidente; el destino de la editorial devuelve 403 a acceso automatizado) y resumen verificado en Europe PMC/PubMed |
| Tamaño de muestra y población | 2.784 genomas de *Streptococcus suis* de origen porcino y humano |
| ¿Replicado? | Parcial. La validación con los aislados de los brotes de China actúa como comprobación externa de generalización, pero no existe aún una validación prospectiva por un grupo independiente con aislados nuevos |
| Criterios de calidad | Es un modelo de predicción con aprendizaje automático. Reporta: discriminación (AUC 0,94), interpretación del modelo (SHAP) y una comprobación de generalización con aislados de brotes. No reporta según el resumen: validación externa prospectiva independiente, calibración de las puntuaciones ni evaluación formal del riesgo de sesgo con PROBAST+AI; el reporte no sigue de forma declarada TRIPOD+AI |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Marco para evaluar el riesgo zoonótico de cepas porcinas emergentes de *S. suis* a partir de su genoma: priorizar la vigilancia de las cepas con puntuación alta (p. ej., dentro del serotipo 2) en la interfaz cerdo–humano, en lugar de tratar todo el serotipo como de igual riesgo |
| Limitaciones | La etiqueta de «potencial zoonótico» se deriva del hospedador de origen de los genomas, no de transmisión observada caso a caso; el desequilibrio entre genomas porcinos y humanos puede sesgar el modelo; la puntuación es una probabilidad del modelo, no una medida directa de virulencia; falta validación prospectiva independiente |
| Registros GMT relacionados | Por determinar |
