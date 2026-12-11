# Fido-SNP: clasificador de aprendizaje automático del impacto funcional de variantes en el genoma del perro

| Elemento | Información |
| --- | --- |
| Publicación | Capriotti E, Montanucci L, Profiti G, Rossi I, Giannuzzi D, Aresu L, Fariselli P. "Fido-SNP: the first webserver for scoring the impact of single nucleotide variants in the dog genome". *Nucleic Acids Research*, 2019;47(W1):W136–W141. [https://doi.org/10.1093/nar/gkz420](https://doi.org/10.1093/nar/gkz420) |
| PMID | 31114899 |
| Especie | Perro (*Canis lupus familiaris*) |
| Tema | IA aplicada a la genómica veterinaria |
| Metodología | Clasificador binario basado en gradient boosting que puntúa el impacto funcional de variantes de un solo nucleótido (SNV) en regiones codificantes y no codificantes del genoma canino, clasificándolas como patogénicas o benignas. Fido-SNP hereda el modelo entrenado de PhD-SNPg, ajustado con unas 35.800 variantes humanas anotadas de ClinVar (∼68% patogénicas); el umbral se optimizó discriminando 1.479 variantes humanas en loci muy conservados frente a ∼3 millones de variantes de dbSNP proyectadas al genoma del perro. La validación se hizo en conjuntos balanceados no vistos: las 75 SNV patogénicas caninas anotadas en OMIA más un número igual de variantes benignas putativas de dbSNP, promediando 10 conjuntos, con una comprobación adicional por validación cruzada de 3 pliegues |
| Tamaño de muestra y población | Entrenamiento heredado: ∼35.800 variantes humanas (ClinVar). Validación canina: 75 SNV patogénicas de OMIA + 75 benignas putativas por conjunto (10 conjuntos balanceados) |
| Hallazgo | En el conjunto de validación canino no visto, Fido-SNP alcanzó una precisión global del 88%, un coeficiente de correlación de Matthews de 0,77 y un área bajo la curva ROC de 0,91, y fue el primer predictor diseñado específicamente para el genoma del perro, cuando las herramientas existentes eran para el genoma humano |
| Evidencia | Moderada: la validación se hizo en datos caninos independientes del entrenamiento, pero el conjunto patogénico es pequeño (75 SNV) y las variantes "benignas" son putativas (proceden de dbSNP, sin confirmación clínica) |
| ¿Replicado? | Parcial: la validación en variantes caninas de OMIA es independiente del entrenamiento (que era humano), pero no existe replicación prospectiva posterior ni evaluación en cohortes clínicas de pacientes |
| Criterios de calidad | Aplica el marco por analogía (herramienta de predicción evaluable con los principios de TRIPOD+AI y STARD-AI). Validación externa: sí, en un conjunto canino no usado en el entrenamiento, aunque pequeño. Riesgo de sesgo: el modelo se entrenó con variantes humanas y se transfiere al perro asumiendo conservación de los loci; las benignas de referencia no están verificadas. Transparencia: artículo de acceso abierto y servidor web público con el método descrito |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Apoyo a la interpretación de variantes nuevas en diagnóstico genético veterinario: priorizar qué SNV caninas merecen confirmación funcional o seguimiento clínico cuando aparece una variante no catalogada |
| Limitaciones | Entrenamiento basado en variantes humanas (transferencia entre especies); solo 75 variantes patogénicas caninas de validación; las benignas son putativas; una puntuación alta no demuestra causalidad y no sustituye a la confirmación experimental |
| Registros GMT relacionados | Por determinar |
