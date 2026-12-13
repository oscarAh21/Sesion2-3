# Entrega Sesión 2 — Younes E · Interfaz unificada de partidas con estado

| Dato | Valor |
| --- | --- |
| Rama local | `feat/partidas-consola` |
| Tarea | Unificar el inicio y el seguimiento de partidas en una sola sección: sin pedir ID ni ganador al iniciar, mostrando estado (`En juego` / `Terminado`), pidiendo el ganador en un diálogo al terminar y permitiendo consultar el estado |
| Revisor de tu PR | **Nasir D** |
| PR que revisas tú | El de **Oscar A** (`feat/valoracion-estrellas`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!IMPORTANT]
> **Orden de merge obligatorio:** **Raghad C (`feat/partidas-logica`) debe hacer merge a `main` ANTES que tú.** Tu código usa `EstadoPartida` y los nuevos métodos de `PartidaService` (`iniciarPartida`, `terminarPartida`, `consultarEstadoPartida`, `listarPartidasEnJuego`).
> Antes de hacer tu merge final a `main`, ejecuta **`git pull origin main`** dentro de tu rama `feat/partidas-consola` y compila todo junto (`./mvnw test-compile`).

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/partidas-consola
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/partidas-consola`

## 2. Copiar los archivos

Todos son **Reemplazar archivo existente** (copia el archivo de esta carpeta encima del del proyecto, misma ruta):

| Archivo en esta carpeta | Ruta exacta en el proyecto | Acción |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java` | Reemplazar archivo existente |

## 3. Comprobar que compila (con `main` actualizado tras el merge de Raghad C)

```bash
git pull origin main
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw test-compile     # En Windows: .\mvnw.cmd test-compile
cd ..
```

Prueba manual: `./mvnw exec:java` → pestaña **Partidas e Historial**:
1. Inicia una partida de un juego `Disponible` (solo juego, participantes y fecha; sin ID ni ganador) → aparece en estado `En juego` con ID automático.
2. Intenta iniciar otra partida **del mismo juego** → debe bloquearse.
3. Inicia una partida de **otro juego** → debe permitirse simultáneamente.
4. Intenta iniciar una partida de un juego `Dañado` o `Prestado` → debe bloquearse mostrando el estado.
5. Selecciona una fila `En juego` → pulsa **Consultar estado** → pulsa **Terminar partida** y prueba los 3 casos (*Individual*, *Equipo* y *Sin ganador*).

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`PartidaTableModel`**:
  - Añade la columna `"Estado"` (`En juego` / `Terminado`) y el helper `getPartidaEn(int fila)`.
  - Mientras una partida está `En juego`, muestra `"-"` en las columnas de ganador.
- **`PartidasPanel`**:
  - Formulario superior unificado **Iniciar nueva partida (RF-05)**: muestra **Juego**, panel informativo (incluye **Estado** del juego), **Participantes** y **Fecha**. No pide ID ni ganador.
  - Pestaña única **Partidas** con filtro por juego, **Ver todas**, **Terminar partida** y **Consultar estado** (todo operando sobre la fila seleccionada con `convertRowIndexToModel`, sin campo de ID).
  - Al pulsar **Terminar partida** sobre una partida `En juego`, abre un diálogo modal para registrar el resultado (*Partida sin ganador*, *Ganador* y *Tipo ganador*: `Individual` / `Equipo`) antes de llamar a `partidaService.terminarPartida(...)`.
  - Etiqueta superior de resumen con el número de partidas en juego actualmente.
  - Mantiene intacta la pestaña **Juegos jugados en el último año**.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java
git status
git commit -m "feat(partidas): unificar interfaz y pedir ganador al terminar"
git push -u origin feat/partidas-consola
```

Comprueba en el segundo `git status` que **solo** aparecen esos 2 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/partidas-consola`.
2. Título: `feat: interfaz unificada de partidas con estado y ganador al terminar`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Nasir D.**
5. Antes de pulsar **Merge pull request**, asegúrate de que el PR de **Raghad C** ya está fusionado en `main`, ejecuta `git pull origin main` en tu rama y verifica que `./mvnw test-compile` termina sin errores.
6. Tu revisión pendiente: el PR de **Oscar A** (`feat/valoracion-estrellas`). Comprueba que la valoración se muestra en estrellas enteras (`★★★☆☆`) y se mantiene la validación 1-5.
