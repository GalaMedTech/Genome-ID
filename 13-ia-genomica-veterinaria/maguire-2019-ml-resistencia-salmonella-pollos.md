# Aprendizaje automático para identificar los motores principales de la resistencia antimicrobiana en *Salmonella* de pollos de engorde

| Elemento | Información |
| --- | --- |
| Publicación | Maguire F, Rehman MA, Carrillo C, Diarra MS, Beiko RG. "Identification of Primary Antimicrobial Resistance Drivers in Agricultural Nontyphoidal Salmonella enterica Serovars by Using Machine Learning". *mSystems*, 2019;4(4):e00211-19. [https://doi.org/10.1128/mSystems.00211-19](https://doi.org/10.1128/mSystems.00211-19) |
| PMID | 31387929 |
| Especie | Pollo de engorde (patógeno: *Salmonella enterica* no tifoidea, 7 serovares) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Secuenciación y ensamblado de 97 genomas de *Salmonella* no tifoidea aislados de pollos de engorde en granjas de Columbia Británica (Canadá) entre 2005 y 2008. Se entrenaron modelos de aprendizaje automático para predecir el fenotipo de resistencia a 7 antibióticos (amoxicilina-ácido clavulánico, ampicilina, cefoxitina, ceftiofur, ceftriaxona, estreptomicina y tetraciclina) de dos maneras: regresión logística con anotaciones de genes de resistencia conocidos como variables, y máquinas de cobertura de conjuntos (SCM) con k-meros, sin referencia previa. Combinando los k-meros inferidos y los pesos de la regresión se identificaron los genes responsables principales de cada resistencia |
| Tamaño de muestra y población | 97 genomas bacterianos de 7 serovares, aislados de pollos de engorde de una región (Columbia Británica) en 2005–2008 |
| Hallazgo | Los modelos alcanzaron precisiones de 0,92–0,99 (regresión logística con genes conocidos) y de 0,91–1,0 (SCM con k-meros). El análisis identificó como motores principales la β-lactamasa CMY-2 de tipo AmpC para la resistencia a β-lactámicos y las fosfotransferasas APH(6)-Id y APH(3″)-Ib para la estreptomicina, lo que muestra que el aprendizaje automático puede servir también para explicar la resistencia, no solo para predecirla |
| Evidencia | Moderada: dos enfoques de modelado convergentes y confirmación biológica de los genes señalados; muestra pequeña (97 genomas) de una sola región y un solo periodo |
| ¿Replicado? | No: validación cruzada interna sobre los mismos 97 genomas; sin validación en aislados de otras regiones o periodos |
| Criterios de calidad | Aplica el marco por analogía (modelo de predicción evaluable con TRIPOD+AI y STARD-AI). Validación externa: no reportada. Riesgo de sesgo: no se reporta evaluación formal; la precisión alta puede reflejar que la resistencia en esta población depende de pocos genes bien conocidos. Transparencia: artículo de acceso abierto con métodos y genes identificados reportados |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Vigilancia genómica de la resistencia antimicrobiana en producción avícola: priorizar los genes de resistencia que conviene monitorizar en granja y anticipar fenotipos desde la secuencia |
| Limitaciones | Solo 97 genomas, de una región y de 2005–2008; la epidemiología de la resistencia cambia con el tiempo, por lo que el modelo no se ha probado en poblaciones actuales ni de otros países |
| Registros GMT relacionados | Por determinar |
