# Servicio de oráculo en blockchain para verificar la huella de ADN del ganado

> **Nota:** este estudio es el más DIRECTO del tema: verifica huellas de ADN de ganado mediante blockchain. No es, sin embargo, un sistema de credenciales genéticas animales desplegado: es un capítulo de congreso revisado por pares que diseña e implementa un servicio oráculo y lo evalúa con un estudio de caso. No debe citarse como prueba de un pasaporte genético animal en uso.

| Elemento | Información |
| --- | --- |
| Publicación | Pasdar A, Lee YC, Ryan P, Dong Z. "A Blockchain Oracle-Based API Service for Verifying Livestock DNA Fingerprinting". *Lecture Notes in Computer Science* (Service-Oriented Computing – ICSOC 2022 Workshops), 2023, pp. 80–91. [https://doi.org/10.1007/978-3-031-26507-5_7](https://doi.org/10.1007/978-3-031-26507-5_7) |
| Especie | Ganado (livestock; bovino en el caso de uso) |
| Tema | Blockchain y credenciales genéticas (verificación de huella de ADN ganadera para trazabilidad de productos) |
| Metodología | Diseño e implementación de un servicio oráculo en blockchain (Livestock Blockchain Oracle, LBO): contratos inteligentes que gestionan la recuperación y verificación de datos frente a proveedores externos de datos, con una API que conecta la blockchain con esos proveedores |
| Hallazgo | El oráculo permite verificar la huella de ADN de productos ganaderos a través de blockchain, aportando un método fiable y conveniente para que un comprador compruebe el producto; el servicio se evaluó mediante un estudio de caso real |
| Evidencia | Débil-moderada: diseño e implementación con estudio de caso, sin ensayo comparativo ni despliegue a gran escala reportado |
| Criterios de calidad | No aplica directamente (no es un modelo de IA/predicción; es un servicio oráculo blockchain con estudio de caso). Principios: implementación descrita y evaluación con caso real; sin validación externa independiente ni replicación reportada |
| Evidencia clínica | Sin evidencia clínica a gran escala publicada |
| Aplicación | Patrón directamente transferible a Genome ID: un oráculo que consulta la fuente de datos genómicos fuera de cadena y devuelve a la cadena una verificación (hash/firma) permite comprobar una credencial genética sin exponer el dato genómico completo |
| Limitaciones | Es un capítulo de congreso, no un sistema en producción; el estudio de caso no demuestra adopción en la cadena ganadera real; el problema del oráculo (confiar en la fuente externa de datos) no queda resuelto, solo gestionado; no evalúa credenciales genéticas de animales de compañía ni pedigrí |
