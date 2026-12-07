# Genoma canino de referencia GSD_1.0

| Elemento | Información |
| --- | --- |
| Publicación | Wang C, Wallerman O, Arendt ML, Sundström E, Karlsson Å, Nordin J, Mäkeläinen S, Rosengren Pielberg G, Hanson J, Ohlsson Å, et al. "A novel canine reference genome resolves genomic architecture and uncovers transcript complexity". *Communications Biology*, 2021;4:185. [https://doi.org/10.1038/s42003-021-01698-x](https://doi.org/10.1038/s42003-021-01698-x) |
| Especie | Perro doméstico (*Canis familiaris*) |
| Tema | Genómica animal |
| Metodología | Ensamblaje *de novo* con lecturas largas PacBio (~100×), lecturas ligadas 10x Genomics Chromium (94×) y ligación de proximidad Hi-C (48×) de una hembra Pastor Alemán de 12 años ("Mischka"); anotación con RNA-seq de lecturas largas y cortas de 40 tejidos, miRNA-seq y ATAC-seq; secuenciación con lecturas ligadas 10x de 27 perros de 19 razas |
| Hallazgo | Nuevo genoma canino de referencia GSD_1.0 (UU_Cfam_GSD_1.0 / canFam4): contigüidad 55 veces mayor que CanFam3.1 (contig N50 de 14,8 Mb, solo 367 huecos en los andamios cromosómicos); el 32,1 % de los huecos de CanFam3.1 cerrados en GSD_1.0 contenía elementos funcionales antes ocultos (promotores, genes y miARN); se completaron regiones clave como el antígeno leucocitario canino (DLA), el receptor de células T (TCR) y 366 genes de cáncer de COSMIC; la anotación resultó en 159 000 transcritos en 29 583 genes; la secuenciación de 27 perros de 19 razas descubrió 22,1 millones de SNP, indels y variantes estructurales mayores |
| Evidencia | Muy sólida: ensamblaje con tres tecnologías complementarias y anotación funcional extensa (RNA-seq, miRNA-seq, ATAC-seq), publicado en *Communications Biology*; adoptado como genoma canino de referencia actual (canFam4) |
| Criterios de calidad | No aplica directamente (no es un modelo de IA/predicción; es un genoma de referencia). Principios que sí cumple: recurso revisado por pares en *Communications Biology*; validación con transferencia (liftover) de los huecos de CanFam3.1 y catálogo de regiones "oscuras" del genoma canino para rescatar mapeos. No es una validación clínica ni un modelo. |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Referencia actual para identificación genética, GWAS, pruebas de enfermedades hereditarias y estudios de cáncer en perros; base para la genómica comparada perro–humano y para rescatar variantes en regiones genómicas difíciles de mapear |
| Limitaciones | Se basa en una sola hembra Pastor Alemán, por lo que no captura toda la diversidad entre razas caninas; es una referencia lineal, no un pangenoma; no identifica por sí mismo variantes causales de enfermedad |
