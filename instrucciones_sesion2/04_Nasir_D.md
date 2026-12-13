# Entrega Sesión 2 — Nasir D · Acuerdos v2 y ADR-001

| Dato | Valor |
| --- | --- |
| Rama local | `docs/acuerdos-y-adr-v2` |
| Tarea | Actualizar la tabla de acuerdos con los 3 cambios de la Sesión 2 y documentar el ADR para las partidas con estado |
| Revisor de tu PR | **Raghad C** |
| PR que revisas tú | El de **Younes E** (`feat/partidas-consola`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b docs/acuerdos-y-adr-v2
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b docs/acuerdos-y-adr-v2`

## 2. Copiar los archivos

| Archivo en esta carpeta | Ruta exacta en el proyecto | Acción |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/doc/requisitos.md` | `2026-2027_IS2_PROYECTO_L2_G2/doc/requisitos.md` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/doc/adr/ADR-001-partidas-con-estado.md` | `2026-2027_IS2_PROYECTO_L2_G2/doc/adr/ADR-001-partidas-con-estado.md` | **Crear archivo nuevo** |

## 3. Comprobar que todo se ve bien

No modificas código Java, pero puedes abrir ambos archivos `.md` en la vista previa de Markdown de VS Code / GitHub para confirmar que las tablas y el diagrama Mermaid de `ADR-001-partidas-con-estado.md` se renderizan correctamente.

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`doc/requisitos.md`**:
  - Se actualiza `A-10` marcándolo como sustituido por `A-20` (v2).
  - Se añade la subsección **Acuerdos v2 (Sesión 2, confirmados tras el BTC)** con:
    - `A-19`: valoración en estrellas enteras (1 a 5).
    - `A-20`: eliminación de la búsqueda por nombre exacto, unificada en filtro por nombre parcial.
    - `A-21`: partidas con estado (`EN_JUEGO` / `TERMINADO`), máximo una `EN_JUEGO` a la vez, almacenadas en memoria.
  - Se actualizan alcance, `RF-01.3` (eliminado en v2), `RF-03.5` (estrellas), nuevo `RF-06` (partidas con estado), criterios de aceptación, reglas de negocio 14-15 y la matriz de trazabilidad.
- **`doc/adr/ADR-001-partidas-con-estado.md`** (nuevo):
  - Documenta por qué se amplía `Partida` con `EstadoPartida` (en vez de crear una entidad duplicada), por qué se añade `PartidaEnMemoriaRepositorio` reutilizando `PartidaRepositorio`, y por qué la regla "una sola partida en juego" vive en la capa de aplicación (`PartidaService`).
  - Explica que los cambios A-19 y A-20 no requieren cambios arquitectónicos.
  - Incluye diagrama de capas en Mermaid, consecuencias positivas/negativas y alternativas descartadas.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/doc/requisitos.md 2026-2027_IS2_PROYECTO_L2_G2/doc/adr/ADR-001-partidas-con-estado.md
git status
git commit -m "docs: actualizar acuerdos v2 (A-19..A-21) y añadir ADR-001 partidas con estado"
git push -u origin docs/acuerdos-y-adr-v2
```

Comprueba en el segundo `git status` que **solo** aparecen esos 2 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `docs/acuerdos-y-adr-v2`.
2. Título: `docs: acuerdos v2 y ADR-001 de partidas con estado`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Raghad C.**
5. Tu revisión pendiente: el PR de **Younes E** (`feat/partidas-consola`). Comprueba que las opciones para iniciar, terminar y consultar el estado de una partida llaman correctamente a los métodos de `PartidaService` y que compila tras integrar los cambios de Raghad.
