# Entrega Sesión 2 — Younes E · Interfaz de partidas con estado

| Dato | Valor |
| --- | --- |
| Rama local | `feat/partidas-consola` |
| Tarea | Añadir en la interfaz las opciones para iniciar partida, terminar partida y consultar su estado (`EN_JUEGO` / `TERMINADO`), llamando a los métodos de Raghad C |
| Revisor de tu PR | **Nasir D** |
| PR que revisas tú | El de **Oscar A** (`feat/valoracion-estrellas`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!IMPORTANT]
> **Orden de merge obligatorio:** **Raghad C (`feat/partidas-logica`) debe hacer merge a `main` ANTES que tú.** Tu código usa `EstadoPartida` y los nuevos métodos de `PartidaService` (`iniciarPartida`, `terminarPartida`, `consultarEstadoPartida`, `obtenerPartidaEnJuego`, `listarPartidasConEstado`).
> Antes de hacer tu merge final a `main`, ejecuta **`git pull origin main`** dentro de tu rama `feat/partidas-consola` y compila todo junto (`./mvnw compile` o `./mvnw test-compile`).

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

Prueba manual: `./mvnw exec:java` → pestaña **Partidas e Historial** → subpestaña **Partidas en curso (estado)**:
1. Selecciona un juego, introduce un número de participantes válido y pulsa **Iniciar partida** → aparece en la tabla en estado `En juego`.
2. Intenta iniciar otra partida → debe mostrar error indicando que ya hay una partida `EN_JUEGO`.
3. Pulsa **Consultar estado** → muestra `En juego`.
4. Pulsa **Terminar partida** → cambia a `Terminado` y ya permite iniciar una nueva partida.

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`PartidaTableModel`**:
  - Se añade la columna `"Estado"` (`p.getEstado().getEtiqueta()`).
  - Nuevo método auxiliar `Partida getPartidaEn(int fila)` para leer la fila seleccionada en la tabla.
- **`PartidasPanel`**:
  - Nueva subpestaña **"Partidas en curso (estado)"** dentro de la pestaña *Partidas e Historial*.
  - Controles para:
    - **Iniciar partida** (`cmbJuegoEnCurso`, `txtParticipantesEnCurso`, botón *Iniciar partida*) → llama a `partidaService.iniciarPartida(juegoId, participantes)`.
    - **Terminar partida** (`txtIdPartidaEstado` o fila seleccionada; si está vacío usa la partida en juego) → llama a `partidaService.terminarPartida(partidaId)`.
    - **Consultar estado** → llama a `partidaService.consultarEstadoPartida(partidaId)` y muestra `EstadoPartida.getEtiqueta()`.
  - Etiqueta informativa (`lblPartidaEnJuego`) que indica en todo momento si hay una partida en juego o si se puede iniciar una nueva, alimentada por `partidaService.obtenerPartidaEnJuego()`.
  - Tabla sincronizada mediante `partidaService.listarPartidasConEstado()`.
  - Captura `DominioException` y `PersistenciaException` mostrando el mensaje del servicio (no duplica reglas de negocio en la interfaz).

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java
git status
git commit -m "feat(partidas): añadir interfaz para iniciar, terminar y consultar estado"
git push -u origin feat/partidas-consola
```

Comprueba en el segundo `git status` que **solo** aparecen esos 2 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/partidas-consola`.
2. Título: `feat: controles para iniciar, terminar y consultar estado de partidas`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Nasir D.**
5. Antes de pulsar **Merge pull request**, asegúrate de que el PR de **Raghad C** ya está fusionado en `main`, ejecuta `git pull origin main` en tu rama y verifica que `./mvnw test-compile` termina sin errores.
6. Tu revisión pendiente: el PR de **Oscar A** (`feat/valoracion-estrellas`). Comprueba que la valoración se muestra en estrellas enteras (`★★★☆☆`) y se mantiene la validación 1-5.
