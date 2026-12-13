# Instrucciones de la Sesión 2

Guías paso a paso (línea a línea) para cada integrante del grupo. **El código no se incluye aquí**: cada integrante debe crear su propia rama, aplicar los cambios indicados en su guía, hacer commit, abrir su Pull Request y asignar a su revisor.

## Resumen rápido

| # | Integrante | Rama | Revisor de su PR | PR que revisa | Guía |
| --- | --- | --- | --- | --- | --- |
| 1 | **Oscar A** | `feat/partidas-logica` | Younes E | Lobna B | [Ver instrucciones](01_Oscar_A.md) |
| 2 | **Lobna B** | `feat/unificar-busqueda` | Oscar A | Raghad C | [Ver instrucciones](02_Lobna_B.md) |
| 3 | **Raghad C** | `feat/valoracion-estrellas` | Lobna B | Nasir D | [Ver instrucciones](03_Raghad_C.md) |
| 4 | **Nasir D** | `docs/acuerdos-y-adr-v2` | Raghad C | Younes E | [Ver instrucciones](04_Nasir_D.md) |
| 5 | **Younes E** | `feat/partidas-consola` | Nasir D | Oscar A | [Ver instrucciones](05_Younes_E.md) |

## Orden de merge importante

1. **Oscar A**, **Lobna B**, **Raghad C** y **Nasir D** pueden abrir sus PR en paralelo.
   - *Nota:* **Lobna B** y **Raghad C** editan `CatalogoPanel.java` en líneas distintas (se fusiona sin conflictos; el segundo en hacer merge debe hacer antes `git pull origin main`).
2. **Oscar A (`feat/partidas-logica`) debe hacer merge a `main` ANTES que Younes E (`feat/partidas-consola`).**
3. **Younes E** debe ejecutar `git pull origin main` en su rama y comprobar `./mvnw test-compile` antes de hacer su merge final.

> [!IMPORTANT]
> Esta carpeta `instrucciones_sesion2/` contiene **únicamente** guías en Markdown para visualizarlas en GitHub. Al final de la sesión se puede eliminar si se desea. **Nunca** subas `entregas_sesion2/` al repositorio.
