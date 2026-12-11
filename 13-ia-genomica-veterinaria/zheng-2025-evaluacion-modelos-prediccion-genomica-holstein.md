# Evaluación comparativa de modelos bayesianos, ponderados por SNP y de aprendizaje automático para predicción genómica en Holstein

| Elemento | Información |
| --- | --- |
| Publicación | Zheng W, Zhang Q, He J, Han B, Zhang Q, Sun D. "Comparative evaluation of SNP-weighted, Bayesian, and machine learning models for genomic prediction in Holstein cattle". *BMC Genomics*, 2025;26:1037. [https://doi.org/10.1186/s12864-025-12218-0](https://doi.org/10.1186/s12864-025-12218-0) |
| PMID | 41225340 |
| Especie | Bovino (*Bos taurus*, Holstein) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Comparación sistemática de modelos de predicción genómica en 16.122 bovinos Holstein con 122.672 SNP y valores genéticos estimados (EBV) de nueve rasgos. Se construyó una red neuronal con atención y priores dinámicos (DPAnet) alimentada con pesos de SNP procedentes de GWAS y de BayesBπ, y un GBLUP ponderado (WGBLUP); ambos se compararon con GBLUP, cuatro métodos bayesianos (entre ellos BayesR y BayesCπ), regresión de vectores de soporte (SVR) y regresión kernel ridge (KRR), mediante validación cruzada de 5 pliegues con 5 repeticiones |
| Tamaño de muestra y población | 16.122 bovinos Holstein; 122.672 SNP; nueve rasgos evaluados a partir de sus EBV |
| Hallazgo | El método bayesiano BayesR obtuvo la mayor precisión media (0,625), por encima de todos los modelos ponderados y de aprendizaje automático. DPAnet mejoró a GBLUP en porcentaje de grasa (+3,0%), porcentaje de proteína (+1,1%) y un rasgo de conformación (+1,1%), y en tres rasgos de tipo los mejores fueron SVR, KRR y DPAnet; sin embargo, los métodos avanzados requirieron de media más de seis veces el tiempo de cómputo de GBLUP, lo que limita su escalabilidad práctica |
| Evidencia | Moderada-alta como comparación de métodos: muestra muy grande y evaluación repetida y sistemática; los fenotipos son EBV (estimaciones previas) y no registros directos, y todo procede de un único conjunto de datos |
| ¿Replicado? | No: validación cruzada interna dentro del mismo conjunto de datos; sin cohorte externa |
| Criterios de calidad | Sí aplica directamente el marco TRIPOD+AI, PROBAST+AI y STARD-AI. Validación externa: no reportada. Riesgo de sesgo: no se reporta evaluación formal PROBAST; predecir EBV en lugar de fenotipos puede inflar la precisión aparente. Transparencia: artículo de acceso abierto con precisiones y costes computacionales reportados por método |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Referencia empírica para decidir cuándo compensa la complejidad: en datos Holstein de este tamaño, los métodos bayesianos clásicos superan en media a las redes neuronales, y GBLUP mantiene el mejor equilibrio entre precisión y coste |
| Limitaciones | Un solo conjunto de datos y una sola raza; fenotipos derivados (EBV); los métodos de aprendizaje automático no justificaron su coste computacional en la precisión media |
| Registros GMT relacionados | Por determinar |
