# Genome ID — Biblioteca de evidencia

Biblioteca de conocimiento de GalaMedTech que organiza la evidencia científica disponible sobre identificación genética multiespecie en salud animal, como base para el desarrollo de Genome ID.

El alcance de Genome ID es multiespecie: no está limitado a una o dos especies. Cubre múltiples especies y su alcance concreto se irá definiendo conforme se vaya informando y ampliando la biblioteca con nuevos estudios.

Genome ID es un proyecto en desarrollo. Este repositorio no es todavía un producto ni un servicio: es el compendio de estudios que permitirá construirlo con sustento científico.

### Para qué sirve

- Reunir en un solo lugar los estudios relevantes, en lugar de tenerlos dispersos en miles de publicaciones.
- Evaluar qué marcadores y métodos funcionan, en distintas especies, con qué nivel de evidencia y con qué limitaciones.
- Servir de consulta para profesionales veterinarios, especialistas e investigadores en salud animal.
- Dar sustento verificable a los contenidos y a las decisiones futuras de GalaMedTech.

### Qué organiza

- [Identificación genética individual](01-identificacion-genetica-individual/)
- [Marcadores SNP y STR](02-marcadores-snp-str/)
- [Genómica animal](03-genomica-animal/)
- [Enfermedades hereditarias](04-enfermedades-hereditarias/)
- [Variantes asociadas con características físicas](05-variantes-rasgos-fisicos/)
- [Pruebas genéticas veterinarias](06-pruebas-geneticas-veterinarias/)
- [Bioinformática y análisis de datos](07-bioinformatica-analisis-datos/)
- [Blockchain y credenciales genéticas](08-blockchain-credenciales-geneticas/)

### Cómo se organiza

El repositorio tiene una carpeta por tema. Dentro de cada carpeta, un archivo por estudio.

Cada estudio se registra con la misma ficha, para poder comparar, buscar y reutilizar la información:

| Elemento | Información |
| --- | --- |
| Publicación | Nombre y enlace del estudio |
| Especie | Especie estudiada |
| Tema | Genética, enfermedad, rasgos, etc. |
| Metodología | SNP, STR, secuenciación, etc. |
| Hallazgo | Qué descubrieron |
| Evidencia | Qué tan sólida es |
| Criterios de calidad | Evaluación de la solidez de la evidencia con el marco TRIPOD+AI, PROBAST+AI y STARD-AI |
| Evidencia clínica | Si existe evidencia en historias clínicas a gran escala (VetCompass, Banfield) o en cohortes grandes publicadas que confirme el marcador en poblaciones reales, con su fuente publicada; si no existe, "Sin evidencia clínica a gran escala publicada" |
| Aplicación | Cómo podría utilizarse |
| Limitaciones | Qué no demuestra el estudio |

Ver la plantilla en [TEMPLATE.md](TEMPLATE.md).

### Criterios de calidad

Para evaluar qué tan sólida es la evidencia de cada estudio, la biblioteca usa como marco tres estándares de la medicina humana: TRIPOD+AI, PROBAST+AI y STARD-AI. No existe una versión veterinaria de ninguno de los tres, por lo que se aplican aquí como marco de referencia, no como norma veterinaria.

- **TRIPOD+AI (2024, BMJ)**: lista de 27 ítems que debe cumplir el informe de un modelo de predicción — qué datos se usaron, cómo se calibró y cómo se validó. Sirve para comprobar si un estudio reporta lo necesario para reproducir y evaluar el modelo.
- **PROBAST+AI (2025, BMJ)**: herramienta para juzgar el riesgo de sesgo y la aplicabilidad de un modelo de predicción — 16 preguntas de señalización para el desarrollo y 18 para la evaluación. Sirve para detectar sesgos, por ejemplo datos de prueba ya vistos en el entrenamiento o muestras de un solo centro.
- **STARD-AI (2025, Nature Medicine)**: 18 ítems añadidos a la lista clásica de estudios de precisión diagnóstica, específicos para IA. Sirve para comprobar si un estudio de precisión diagnóstica reporta sensibilidad, especificidad y valores predictivos con el contexto necesario: prevalencia, verdad de referencia y validación externa.

Cómo se usan en la biblioteca:

- En estudios con modelos de IA o de predicción, los tres criterios se aplican directamente: la ficha anota si el estudio reporta validación externa, si evaluó el riesgo de sesgo y si su reporte es transparente y reproducible.
- En el resto de los estudios (genética clásica: marcadores SNP/STR, genomas de referencia, GWAS, pruebas genéticas), los criterios no aplican directamente, pero sus principios sí: validación externa o replicación independiente, riesgo de sesgo, tamaño de muestra y transparencia del reporte. La ficha lo anota como tal.
- Ninguno de los 16 estudios iniciales es un modelo de IA o de predicción clínica, por lo que en esta primera tanda los criterios se aplican por principios. Los estudios nuevos — incluidas las actualizaciones semanales — llevarán el campo "Criterios de calidad" desde su primera versión, con la evaluación directa cuando el estudio sea un modelo de IA.

### Evidencia clínica y perfiles de riesgo

Además de la ficha de cada estudio, la biblioteca añade una capa de evidencia clínica: el campo "Evidencia clínica" (campo 10, después de "Criterios de calidad") anota si existe evidencia en historias clínicas a gran escala (VetCompass, Banfield State of Pet Health) o en cohortes grandes publicadas que confirme el marcador en poblaciones reales, con su fuente publicada. Cuando no existe evidencia publicada, la ficha lo dice exactamente así: "Sin evidencia clínica a gran escala publicada". Solo se usa información publicada y verificable; no se inventan datos, cifras ni estudios.

- [Análisis de huecos](analisis-huecos.md): cruza la carga clínica publicada por raza y enfermedad con los estudios de la biblioteca y prioriza qué estudios buscar en las próximas actualizaciones semanales.
- [Perfiles de riesgo por raza](perfiles-riesgo/): perfiles para el [bulldog francés](perfiles-riesgo/bulldog-frances.md), el [labrador retriever](perfiles-riesgo/labrador-retriever.md) y el [san bernardo](perfiles-riesgo/san-bernardo.md), que cruzan los marcadores genéticos de la biblioteca con la prevalencia clínica publicada.

### Criterio de inclusión

Solo se incluyen estudios reales y verificables, con su referencia y, cuando existe, su enlace DOI. No se incluyen estudios, cifras ni conclusiones que no puedan comprobarse en la publicación original.

El compendio se construye por etapas: primero los estudios clave de cada tema y, después, ampliaciones progresivas. No pretende contener de una vez toda la literatura disponible.

### Qué no es este repositorio

- No es una plataforma web ni sustituye a galamedtech.com.
- No ofrece todavía identificación genética ni ningún servicio comercial.
- No sustituye el criterio clínico veterinario ni la lectura de la publicación original.

En una etapa posterior, el contenido de este repositorio podrá presentarse como una sección de la plataforma de GalaMedTech. El repositorio es la fuente; la web será la forma de presentarlo.
