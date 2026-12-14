# Informes de pruebas – Problema 3 (Riego de invernaderos)

**Pareja responsable (Paso 3):** Pareja 2 – Tomas Alberto Castro y Helena Simarro Rodríguez
**Rama:** [hotfix](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P3/tree/hotfix)
**Fecha de los resultados:** 14/12/2026

Resultados generados con `mvn clean verify` a partir de los casos de prueba diseñados por la Pareja 1 (apartados 5 a 8 del enunciado ET.02.01: each use, pairwise, cobertura de decisiones y MC/DC).

## Resultados de los tests (Surefire)

| Módulo | Tests | Fallos | Errores | Omitidos |
|---|---|---|---|---|
| ISO2-2026-GrupoC.04-Testing-P3 | 236 | 0 | 0 | 0 |

<img width="1560" height="306" alt="Surefire" src="https://github.com/user-attachments/assets/999a5b10-a5ab-48ff-8b6d-4bc87daefffa" />

## Cobertura (JaCoCo)

| Módulo | Cobertura de sentencias | Cobertura de líneas | Cobertura de ramas |
|---|---|---|---|
| ISO2-2026-GrupoC.04-Testing-P3 | 85 % | 83,6 % | 88 % |

Objetivo del enunciado: al menos un 80 % de cobertura. [Se cumple / No se cumple].

<img width="1917" height="262" alt="jacoco" src="https://github.com/user-attachments/assets/44f8dc02-1935-4796-ad83-3689cdd107b1" />

## Tests implementados

| Unidad | Clase de test | Técnicas |
|---|---|---|
| U1 – `MotorRecomendacionRiego.recomendar` | `MotorRecomendacionRiegoTest` | each use, pairwise, decisiones, MC/DC |
| U2 – constructor de `LecturaSensores` | `LecturaSensoresTest` | each use, pairwise, decisiones, MC/DC |
| U3 – `Recomendacion.implicaRiego` | `RecomendacionTest` | una prueba por constante del enum |
| Capa de presentación | `AplicacionRiegoTest` | prueba de integración, añadida para alcanzar el 80 % de cobertura |

Los casos pairwise se leen de dos ficheros CSV (`src/test/resources`). Cada test lleva en su nombre el identificador del caso del documento de diseño (EU-, PW-, PC-, DC-, MC-).

## Fallos detectados

Ningún test ha fallado.