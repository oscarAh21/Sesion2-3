# Instrucciones de la Sesión 3

Guías paso a paso para cada integrante del grupo (Pruebas, Depuración, Mutación, Calidad con SonarQube y Release `v3.0`). **Solo se incluyen archivos Markdown**: cada integrante crea su propia rama, añade su clase de test o aplica los cambios indicados en su guía, abre su Pull Request y asigna a su revisor.

## Resumen rápido

| # | Integrante | Rama | Revisor de su PR | PR que revisa | Guía |
| --- | --- | --- | --- | --- | --- |
| 1 | **Oscar A** | `test/caja-negra-estados` | Nasir D | Lobna B | [Ver instrucciones](01_Oscar_A.md) |
| 2 | **Lobna B** | `test/caja-blanca-jacoco` | Oscar A | Raghad C | [Ver instrucciones](02_Lobna_B.md) |
| 3 | **Raghad C** | `test/integracion-mutante` | Lobna B | Younes E | [Ver instrucciones](03_Raghad_C.md) |
| 4 | **Younes E** | `fix/depuracion-regresion` | Raghad C | Nasir D | [Ver instrucciones](04_Younes_E.md) |
| 5 | **Nasir D** | `refactor/sonarqube-calidad` | Younes E | Oscar A | [Ver instrucciones](05_Nasir_D.md) |

## Orden de merge importante

1. **Oscar A**, **Lobna B**, **Raghad C** y **Younes E** pueden trabajar y abrir sus PR en paralelo (cada uno crea su propia clase `*Test.java`; solo Younes E edita `PartidaService.java`).
2. Todos esos PR (`test/caja-negra-estados`, `test/caja-blanca-jacoco`, `test/integracion-mutante` y `fix/depuracion-regresion`) deben estar fusionados en `main` **antes** de que **Nasir D** cree/actualice `refactor/sonarqube-calidad`, ejecute SonarQube (antes y después de refactorizar) y cree la release **`v3.0`**.

> [!IMPORTANT]
> Esta carpeta `instrucciones_sesion3/` contiene **únicamente** guías en Markdown (`.md`) para visualizarlas en GitHub. **Nunca** subas `entregas_sesion3/` al repositorio.
