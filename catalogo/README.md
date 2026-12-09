# Catálogo público de Genome ID

Catálogo público de variantes genéticas en salud animal: los registros que alimentan el buscador de la página de Genome ID (https://www.galamedtech.com/genome-id).

## Qué contiene

- **genetic_variants.csv** — un registro por gen/variante, con su identificador GMT, condición, especie, razas afectadas, resumen clínico, explicación para tutor, recomendación de tamizaje y referencia.
- **drug_alerts.csv** — alertas de fármacos para ABCB1 (sensibilidad a múltiples fármacos), con nivel de alerta.

## Identificador GMT

Cada registro tiene un identificador único **GMT** (GalaMedTech), que lo identifica y lo hace citable, como lo hacen OMIA o Ensembl. El `gmt_id` es la primera columna del CSV. Los 5 registros destacados son GMT-00001 (SOD1), GMT-00002 (ABCB1), GMT-00003 (POMC), GMT-00004 (FGF4) y GMT-00005 (PKD1). Cada registro del catálogo muestra su GMT en la página de Genome ID y se puede buscar por él.

## Alcance actual

- **496 registros**: 211 bovinos, 114 felinos, 117 caninos y 54 equinos (GMT-00001 a GMT-00496).
- Cada registro está verificado contra OMIA y su estudio original revisado por pares. No se inventan genes, variantes, razas, prevalencias ni DOI.
- Las variantes inciertas o en disputa (VUS) están marcadas como tal en su resumen clínico, para interpretarse con cautela.
- El catálogo crece por especie completa, una especie a la vez, hasta cubrir todas las variantes verificables de esa especie. Felinos completos (2026-12-08). Bovinos completos (2026-12-08). Equinos completos (2026-12-08). Ovinos en curso (recibirán GMT-00497 en adelante).

## Fuentes

- OMIA (Online Mendelian Inheritance in Animals), catálogo de referencia de trastornos y variantes hereditarias en animales.
- Estudios originales revisados por pares (cada registro cita su referencia/DOI).
- Inventario inicial: Donner et al. 2018 (152 variantes, 113 genes únicos).

## Relación con la biblioteca de evidencia

Este catálogo es distinto de la biblioteca de evidencia de este mismo repositorio (las fichas de estudios en las 8 carpetas temáticas). La biblioteca recoge estudios; el catálogo recoge variantes genéticas curadas y verificadas. Ambos se actualizan: la biblioteca a diario con lo recién publicado, el catálogo por especie completa.

## Licencia

Datos abiertos. Ver la licencia del repositorio.
