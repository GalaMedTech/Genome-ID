# Perfil de riesgo por raza — Labrador retriever

Segundo perfil de riesgo de la biblioteca Genome ID. Cruza la carga clínica publicada (VetCompass) con los marcadores genéticos de la biblioteca y con estudios genéticos publicados aún no fichados. Fecha: 30 de noviembre de 2026.

> **Aviso:** este perfil resume evidencia publicada; no es un diagnóstico ni sustituye el criterio clínico veterinario. Las prevalencias son de Reino Unido (2013).

## Carga clínica (VetCompass)

Fuente principal: McGreevy et al. 2018, *Canine Medicine and Genetics* 5:8 (https://doi.org/10.1186/s40575-018-0064-x). Demografía de 33.320 labradores en atención primaria durante 2013; trastornos y mortalidad de una muestra aleatoria de 2.074 (6,2 %). El 61,6 % tuvo al menos un trastorno registrado. Mediana de longevidad: 12,0 años. Primera causa agrupada de muerte: trastorno musculoesquelético (24,5 % de las muertes).

### Trastornos específicos más frecuentes (prevalencia en 2013)

| Trastorno | Prevalencia |
| --- | --- |
| Otitis externa | 10,4 % |
| Sobrepeso/obesidad | 8,8 % |
| Enfermedad articular degenerativa | 5,5 % |

### El color importa: labradores chocolate

- Longevidad mediana: chocolate 10,7 años frente a 12,1 años en no chocolate.
- Otitis externa: chocolate 23,4 %, amarillo 17,0 %, negro 12,8 %.
- Dermatitis piotraumática: chocolate 4,0 %, amarillo 1,6 %, negro 1,1 %.
- Colores registrados: negro 44,6 %, amarillo 27,8 %, chocolate 23,8 %.

Los autores señalan que la relación color–enfermedad puede reflejar un acervo genético reducido al criar para el color chocolate (recesivo), no un efecto directo del gen del color. El color chocolate se debe al locus *TYRP1* (marrón), no al gen *ASIP* de la biblioteca.

## Marcadores genéticos: qué hay en la biblioteca y qué falta

### En la biblioteca (cobertura parcial)

- **Hayward et al. 2019 (imputación, Tema 7)**: el panel de imputación de 365 genomas permitió identificar un locus nuevo en CFA20 asociado a enfermedad del ligamento cruzado craneal. Es el cruce genético más directo con la carga musculoesquelética del labrador, pero la ficha no incluye el estudio de asociación concreto (ver `analisis-huecos.md`).
- **Bannasch et al. 2021 (ASIP, Tema 5)**: explica patrones de color (amarillo, agouti, silla negra, dorso negro). No explica el color chocolate del labrador, que depende de *TYRP1*, ni su asociación con otitis.
- **Sutter et al. 2007 (IGF1, Tema 5)**: determinante mayor del tamaño pequeño; el labrador es una raza grande y el estudio no evalúa su riesgo de enfermedad.

### Publicados pero aún no fichados (candidatos priorizados en `analisis-huecos.md`)

| Trastorno | Gen / marcador publicado | Estudio |
| --- | --- | --- |
| Obesidad y apetito | Deleción de 14 pb en *POMC*; frecuencia alélica 12 %; ~1 de cada 4 labradores porta al menos una copia; +1,9 kg por copia | Raffan et al. 2016, *Cell Metabolism* 23:893–900, https://doi.org/10.1016/j.cmet.2016.04.012 |
| Displasia de cadera | Loci candidatos por GWAS (genes *LAMA2*, *COL6A3*, *GDF15*, *COMP*); enfermedad poligénica, sin marcador único | Lavrijsen et al. 2014, *PLOS ONE* 9:e87735, https://doi.org/10.1371/journal.pone.0087735 |
| Displasia de cadera | Locus en el cromosoma 24 (gen *NDRG3*) en labradores suecos (209 perros con puntuación de cadera) | GWAS en labradores suecos 2024, *Scientific Reports* 14:6090, https://doi.org/10.1038/s41598-024-56060-y |

### Sin marcador genético publicado en la biblioteca ni candidato verificado

Otitis externa (el trastorno más frecuente de la raza, 10,4 %; 23,4 % en chocolate): sin marcador genético de un solo gen en la biblioteca; queda como hueco en `analisis-huecos.md`.

## Lectura conjunta

1. **La carga principal es ótica, ponderal y articular**: otitis externa 10,4 %, sobrepeso/obesidad 8,8 % y enfermedad articular degenerativa 5,5 %. Las tres tienen cruce genético publicado o candidato (otitis: sin candidato; obesidad: *POMC*; articulación: loci de displasia de cadera y locus de ligamento cruzado de Hayward 2019).
2. **La obesidad conecta con la artrosis**: Banfield State of Pet Health 2019 (más de 2,5 millones de perros en 2018) halló artrosis en el 6,1 % de los perros y que los perros con sobrepeso tienen 2,3 veces más probabilidad de diagnóstico de artrosis. El marcador *POMC* es el candidato más directo para fichar.
3. **El color chocolate es un marcador de riesgo clínico, no genético directo**: menor longevidad (10,7 vs. 12,1 años) y más otitis (23,4 % vs. 12,8 % en negro). No debe confundirse con *ASIP*: el chocolate es *TYRP1*.
4. **La displasia de cadera es poligénica**: hay loci candidatos publicados, pero ningún test de un solo marcador; las fichas futuras deben anotarlo así.

## Fuentes

- McGreevy PD, Wilson BJ, Mansfield CS, Brodbelt DC, Church DB, Dhand NK, Soares Magalhães RJ, O'Neill DG. Labrador retrievers under primary veterinary care in the UK: demography, mortality and disorders. *Canine Medicine and Genetics* 2018;5:8. https://doi.org/10.1186/s40575-018-0064-x
- Raffan E et al. A Deletion in the Canine POMC Gene Is Associated with Weight and Appetite in Obesity-Prone Labrador Retriever Dogs. *Cell Metabolism* 2016;23(5):893–900. https://doi.org/10.1016/j.cmet.2016.04.012
- Lavrijsen ICM et al. Genome Wide Analysis Indicates Genes for Basement Membrane and Cartilage Matrix Proteins as Candidates for Hip Dysplasia in Labrador Retrievers. *PLOS ONE* 2014;9(1):e87735. https://doi.org/10.1371/journal.pone.0087735
- Genome wide association study in Swedish Labrador retrievers identifies genetic loci associated with hip dysplasia and body weight. *Scientific Reports* 2024;14:6090. https://doi.org/10.1038/s41598-024-56060-y
- Banfield Pet Hospital. State of Pet Health 2019 (artrosis).
- Hayward JJ et al. Imputation of canine genotype array data using 365 whole-genome sequences improves power of genome-wide association studies. *PLOS Genetics* 2019;15(9):e1008003. https://doi.org/10.1371/journal.pgen.1008003 (ficha en la biblioteca, Tema 7)
