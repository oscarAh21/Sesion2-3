# Entrega Sesión 2 — Oscar A · Valoración en estrellas (1 a 5)

| Dato | Valor |
| --- | --- |
| Rama local | `feat/valoracion-estrellas` |
| Tarea | Mostrar la valoración como estrellas enteras (`★★★☆☆`) manteniendo validación estricta 1-5 |
| Revisor de tu PR | **Younes E** |
| PR que revisas tú | El de **Lobna B** (`feat/unificar-busqueda`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/valoracion-estrellas
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/valoracion-estrellas`

## 2. Copiar los archivos

Todos son **Reemplazar archivo existente** (copia el archivo de esta carpeta encima del del proyecto, misma ruta):

| Archivo en esta carpeta | Ruta exacta en el proyecto | Acción |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Juego.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Juego.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/JuegoTableModel.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/JuegoTableModel.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/ValoracionService.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/ValoracionService.java` | Reemplazar archivo existente |

> [!WARNING]
> `CatalogoPanel.java` también lo modifica Lobna B. Tu versión solo cambia **una línea** (la de `String val = ...` en `mostrarDetalleSeleccionado`). Se ha comprobado que ambos PR se fusionan sin conflictos. Si haces merge **después** de Lobna, ejecuta antes `git pull origin main` en tu rama: Git combinará los dos cambios automáticamente. **No** copies tu `CatalogoPanel.java` encima de una versión que ya tenga los cambios de Lobna.

## 3. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

Prueba manual: `./mvnw exec:java` → pestaña **Valoraciones**: asigna 3 a un juego → debe verse `★★★☆☆` en la tabla, en la etiqueta "Valoración actual" y en **Catálogo**.

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`Juego`** (dominio): nuevas constantes `ESTRELLA_LLENA` (`★`), `ESTRELLA_VACIA` (`☆`), `TEXTO_SIN_VALORACION` y dos métodos:
  - `static String formatearValoracionEstrellas(Integer valoracion)` → `null` ⇒ "Sin valoración"; `3` ⇒ `★★★☆☆`. Reutiliza `validarValoracionOpcional`, así que cualquier valor fuera de 1-5 lanza `ValidacionException` (validación estricta).
  - `String getValoracionEstrellas()` (igual que los ya existentes `getDuracionFormateada()` / `getJugadoresFormateados()`).
- **`JuegoTableModel`**: la columna "Valoración" muestra estrellas → afecta a las tablas de Catálogo, Filtros, Estados, Valoraciones y "Juegos jugados en el último año".
- **`CatalogoPanel`**: el detalle del juego seleccionado muestra estrellas.
- **`ValoracionesPanel`**: la etiqueta "Valoración actual", los mensajes de éxito y el desplegable (renderer `★★★☆☆ (3)`) usan estrellas. El valor seleccionado sigue siendo un `Integer` 1-5, por lo que la validación del servicio no cambia.
- **`ValoracionService`**: el mensaje de "ya tiene una valoración asignada" muestra estrellas.
- No se modifica el CSV: la valoración se sigue guardando como entero.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Juego.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/JuegoTableModel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/ValoracionService.java
git status
git commit -m "feat(valoracion): mostrar la valoración en estrellas enteras (1 a 5)"
git push -u origin feat/valoracion-estrellas
```

Comprueba en el segundo `git status` que **solo** aparecen esos 5 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/valoracion-estrellas`.
2. Título: `feat: valoración en estrellas enteras (1 a 5)`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Younes E.**
5. Tu revisión pendiente: el PR de **Lobna B** (`feat/unificar-busqueda`). Comprueba que compila y que en la pestaña Catálogo ya no existe la búsqueda por nombre exacto.
