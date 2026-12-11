# Aprendizaje automático y aprendizaje profundo para la predicción genómica de rasgos de conducta en vacas Holstein

| Elemento | Información |
| --- | --- |
| Publicación | Pedrosa VB, Chen SY, Gloria LS, Doucette JS, Boerman JP, Rosa GJM, Brito LF. "Machine learning methods for genomic prediction of cow behavioral traits measured by automatic milking systems in North American Holstein cattle". *Journal of Dairy Science*, 2024;107(7):4758–4771. [https://doi.org/10.3168/jds.2023-24082](https://doi.org/10.3168/jds.2023-24082) |
| PMID | 38395400 |
| Especie | Bovino (*Bos taurus*, Holstein norteamericano) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Predicción genómica de dos rasgos de conducta medidos por robots de ordeño —rechazos de ordeño (MREF) y fallos de ordeño (MFAIL)— en 4.511 vacas Holstein genotipadas (57.600 SNP tras control de calidad) con 1.993.509 registros diarios procedentes de 36 estaciones de ordeño automático. Se compararon cuatro métodos: LASSO bayesiano, perceptrón multicapa (MLP), red neuronal convolucional (CNN) y GBLUP |
| Tamaño de muestra y población | 4.511 vacas Holstein de Norteamérica, con casi dos millones de registros diarios de conducta de ordeño |
| Hallazgo | Las precisiones de predicción fueron modestas y parecidas entre métodos (aprox. 0,34–0,37 para MREF y 0,27–0,32 para MFAIL, según el método). Los métodos de aprendizaje profundo (MLP y CNN) superaron ligeramente a GBLUP, pero los propios autores advierten de que la mejora puede no justificar su mayor demanda computacional ni la dificultad de predecir animales no genotipados con estos procedimientos |
| Evidencia | Moderada: muestra grande y fenotipado masivo automatizado, con comparación directa de métodos; rasgos de conducta de heredabilidad baja y validación solo interna |
| ¿Replicado? | No: la evaluación se hizo por validación cruzada dentro de la misma población; no se reporta validación en una cohorte externa |
| Criterios de calidad | Sí aplica directamente el marco TRIPOD+AI, PROBAST+AI y STARD-AI. Validación externa: no reportada. Riesgo de sesgo: no se reporta evaluación formal PROBAST; los fenotipos proceden de sensores comerciales con su propio ruido de medición. Transparencia: métodos y software (Keras/TensorFlow, BLUPF90+) declarados |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Valorar si el aprendizaje profundo compensa en programas reales de mejora genética de rasgos nuevos derivados de sensores (conducta de ordeño), y documentar que la ganancia frente a GBLUP es pequeña en rasgos de baja heredabilidad |
| Limitaciones | Precisión absoluta baja en todos los métodos; una sola población y raza; el aprendizaje profundo exige más cómputo y no predice directamente animales sin genotipar |
| Registros GMT relacionados | Por determinar |
