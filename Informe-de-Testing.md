# 📊 Informe de testing · Problema 3
 
Paso 3 de la Parte Testing: implementación en JUnit 5 de los casos de prueba diseñados en el paso 2 ([PDF](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P3/blob/develop/docs/ISO2-2026-GrupoC.04-Testing-P3.pdf)) y medición con Surefire y JaCoCo.
 
| | |
|---|---|
| **Pareja** | Pareja 2: Tomás Alberto Castro y Helena Simarro Rodríguez |
| **Rama** | `hotfix` → [PR #3](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P3/pull/3) a `develop` |
| **Comando** | `mvn clean verify` |
| **Fecha** | 14/12/2026 |
 
---
 
## 🧪 Surefire · Resultado de los tests
 
| Tests ejecutados | Fallos | Errores | Omitidos | Resultado |
|---:|---:|---:|---:|---|
| 236 | 0 | 0 | 0 | ✅ BUILD SUCCESS |
 
| Clase de test | Tests | Qué prueba |
|---|---:|---|
| `MotorRecomendacionRiegoTest` | 159 | U1: reglas de recomendación de riego |
| `LecturaSensoresTest` | 68 | U2: validaciones del constructor |
| `RecomendacionTest` | 7 | U3: `implicaRiego()` en las 7 constantes |
| `AplicacionRiegoTest` | 2 | Consulta completa y fin de la entrada |
 
### Casos del PDF implementados en `MotorRecomendacionRiegoTest` (U1)
 
| Técnica (apartado del PDF) | Casos | Método de test |
|---|---:|---|
| Conjetura de errores (4): lectura nula (EU-15, PW-119, DC-1, MC-01) | 1 | `lecturaNulaLanzaExcepcion` |
| *Each use* (6): EU-01 a EU-14 | 14 | `eachUse` |
| *Pairwise* (7): PW-1 a PW-118 | 118 | `pairwise` |
| Cobertura de decisiones (8): DC-2 a DC-7 | 6 | `decisiones` |
| MC/DC (9): MC-02 a MC-21 | 20 | `mcdc` |
| **Total** | **159** | |
 
### Casos del PDF implementados en `LecturaSensoresTest` (U2)
 
| Técnica (apartado del PDF) | Casos | Método de test |
|---|---:|---|
| *Each use* (6): EU-C1 a EU-C7 | 7 | `eachUse` |
| *Pairwise* (7): PC-1 a PC-49 | 49 | `pairwise` |
| Cobertura de decisiones (8): DC-C1 a DC-C4 | 4 | `decisiones` |
| MC/DC (9): MC-C1 a MC-C8 | 8 | `mcdc` |
| **Total** | **68** | |
 
En `RecomendacionTest` (U3), los 7 casos de `implicaRiego` (uno por constante) cubren los apartados 6 a 9.
 
Las tablas *pairwise* están en `pairwise_recomendar.csv` y `pairwise_constructor.csv` (`@CsvFileSource`); el resto de casos, en `@CsvSource`, con el identificador de cada uno.
 
---
 
## 📈 JaCoCo · Cobertura
 
| Clase | Instrucciones | Ramas | Líneas |
|---|---:|---:|---:|
| `MotorRecomendacionRiego` | 100 % | 97,1 % | 100 % |
| `LecturaSensores` | 87,5 % | 100 % | 95,0 % |
| `Recomendacion` | 96,2 % | 100 % | 92,9 % |
| `LecturaInvalidaException` | 100 % | – | 100 % |
| `AplicacionRiego` | 88,3 % | 66,7 % | 89,7 % |
| `LectorDatos` | 69,4 % | 57,1 % | 61,5 % |
| `Consola` | 73,5 % | 50,0 % | 66,7 % |
| `EntradaFinalizadaException` | 100 % | – | 100 % |
| `Main` | 0 % | – | 0 % |
| **Total** | **86,0 %** | **88,7 %** | **83,6 %** |
 
✅ **Objetivo de cobertura del 80 % cumplido** (líneas: 83,6 %). El `pom.xml` incluye la regla `check` de JaCoCo con `haltOnFailure` a `true` ([PR #4](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P3/pull/4)): si la cobertura de líneas baja del 80 %, la construcción falla.
 
---
 
## 🖼️ Capturas
 
**Surefire:**
 
<img width="1547" height="560" alt="image" src="https://github.com/user-attachments/assets/230a1385-78b7-4a4e-ba44-c047ca370dc5" />
 
**JaCoCo:**
 
<img width="1347" height="178" alt="image" src="https://github.com/user-attachments/assets/d0d1a810-3a84-44c0-8637-2c4abe86b6f2" />
 
---
 
## 📝 Observaciones
 
- El paquete `dominio` tiene un 95,2 % de instrucciones, un 98,1 % de ramas y un 96,7 % de líneas. Lo que falta de `LecturaSensores` y `Recomendacion` es su método `toString()`.
- La única rama sin cubrir del dominio es `!lluvia` = falso en la regla de Riego Intenso (D7). Es inalcanzable, como avisa el PDF: con humedad < 20 y lluvia, la regla anterior ya devuelve «No Regar».
- El paquete `presentacion` se queda en un 73,0 % de líneas; `AplicacionRiegoTest` es una prueba de integración mínima. Quedan sin probar, entre otros, `Main` y los reintentos ante datos no válidos de `LectorDatos`.
- Los casos *each use* y *pairwise* de U2 que combinan varios valores no válidos no aíslan qué validación ha saltado; eso lo hacen los casos MC/DC.
 
---
 
## 📎 Enlaces
 
- [Inicio de la wiki](Home)
- [Código del P3 (rama `develop`)](https://github.com/AndresMartinMorcillo/-ISO2-2026-GrupoC.04-Testing-P3/tree/develop)
- [Parte Testing (wiki principal)](https://github.com/AndresMartinMorcillo/ISO26-ISO2-C04/wiki/Parte-Testing)