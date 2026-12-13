# Entrega Sesión 2 — Lobna B · Unificación de búsqueda por nombre

| Dato | Valor |
| --- | --- |
| Rama local | `feat/unificar-busqueda` |
| Tarea | Eliminar la búsqueda por nombre exacto, mantener únicamente el filtro por nombre parcial y limpiar el código duplicado |
| Revisor de tu PR | **Oscar A** |
| PR que revisas tú | El de **Raghad C** (`feat/partidas-logica`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/unificar-busqueda
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/unificar-busqueda`

## 2. Copiar los archivos

Todos son **Reemplazar archivo existente** (copia el archivo de esta carpeta encima del del proyecto, misma ruta):

| Archivo en esta carpeta | Ruta exacta en el proyecto | Acción |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/CatalogoService.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/CatalogoService.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/JuegoRepositorio.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/JuegoRepositorio.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvJuegoRepositorio.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvJuegoRepositorio.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` | Reemplazar archivo existente |

> [!WARNING]
> `CatalogoPanel.java` también lo modifica **Oscar A** (solo una línea en `mostrarDetalleSeleccionado`, para mostrar estrellas). Se ha comprobado que ambos PR se fusionan automáticamente sin conflictos. Si haces merge **después** de Oscar, ejecuta antes `git pull origin main` en tu rama. **No** copies tu `CatalogoPanel.java` encima de una versión que ya tenga los cambios de Oscar.

## 3. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

Prueba manual: `./mvnw exec:java` → pestaña **Catálogo**: ya no aparece el campo ni el botón de búsqueda por nombre exacto, sino un aviso indicando que se use la pestaña **Filtros** (coincidencia parcial). Comprueba que **Filtros → Nombre** sigue funcionando normalmente.

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`CatalogoService`** (aplicación): se elimina `buscarPorNombreExacto(String)` y el import no usado de `ValidacionException`. Se actualiza el Javadoc para indicar que la búsqueda por nombre vive únicamente en `FiltroJuegosService#filtrarPorNombre(String)`.
- **`JuegoRepositorio`** (dominio) y **`CsvJuegoRepositorio`** (persistencia): se elimina el método `buscarPorTituloExacto(String)` que quedaba en desuso.
- **`CatalogoPanel`** (presentación): se eliminan el campo `txtNombreExacto`, el botón "Buscar por nombre exacto", el método `buscarPorNombreExacto()` y sus listeners. Se deja el botón "Ver catálogo completo" y una nota orientando al usuario a la pestaña **Filtros**.
- No se modifica `FiltroJuegosService` ni `FiltrosPanel`: la búsqueda por nombre parcial ya existía allí y sigue intacta.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/CatalogoService.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/JuegoRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvJuegoRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java
git status
git commit -m "feat(busqueda): eliminar búsqueda exacta y unificar en filtro parcial"
git push -u origin feat/unificar-busqueda
```

Comprueba en el segundo `git status` que **solo** aparecen esos 4 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/unificar-busqueda`.
2. Título: `feat: unificar búsqueda por nombre (eliminar búsqueda exacta)`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Oscar A.**
5. Tu revisión pendiente: el PR de **Raghad C** (`feat/partidas-logica`). Comprueba que compila, que existen `EstadoPartida` (`EN_JUEGO` / `TERMINADO`) y `PartidaEnMemoriaRepositorio`, y que `PartidaService.iniciarPartida` impide iniciar una nueva partida si ya hay una `EN_JUEGO`.
