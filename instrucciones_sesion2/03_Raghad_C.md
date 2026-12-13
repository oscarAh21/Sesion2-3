# Entrega Sesión 2 — Raghad C · Lógica y persistencia de partidas con estado

| Dato | Valor |
| --- | --- |
| Rama local | `feat/partidas-logica` |
| Tarea | Añadir `EstadoPartida` (`EN_JUEGO` / `TERMINADO`), ganador solo al terminar, restricción por juego y por estado del juego (`Dañado` / `Prestado`), ID automático y persistencia compatible en `CsvPartidaRepositorio` |
| Revisor de tu PR | **Lobna B** |
| PR que revisas tú | El de **Nasir D** (`docs/acuerdos-y-adr-v2`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!IMPORTANT]
> **Orden de merge:** **Tú (Raghad C) debes hacer merge a `main` ANTES que Younes E (`feat/partidas-consola`).** La interfaz de Younes usa `EstadoPartida` y llama directamente a tus métodos (`iniciarPartida`, `terminarPartida`, `consultarEstadoPartida`, `listarPartidasEnJuego`). Avisa a Younes en cuanto tu PR esté fusionado en `main`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/partidas-logica
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/partidas-logica`

## 2. Copiar los archivos

| Archivo en esta carpeta | Ruta exacta en el proyecto | Acción |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java` | **Crear archivo nuevo** |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/PartidaRepositorio.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/PartidaRepositorio.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvPartidaRepositorio.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvPartidaRepositorio.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` | Reemplazar archivo existente |

*(No hay archivos que eliminar respecto a la versión inicial v1, y `Main.java` no necesita cambios.)*

## 3. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`EstadoPartida`** (nuevo enum en `dominio`): `EN_JUEGO("En juego")` y `TERMINADO("Terminado")`, con `getEtiqueta()`, `fromTexto(String)` y `toString()`.
- **`Partida`** (dominio):
  - Nuevo atributo `estado` (`EstadoPartida`). Constructor original de 6 parámetros mantenido (asigna `TERMINADO`); nuevo constructor de 7 parámetros que impide crear una partida `EN_JUEGO` con ganador.
  - Nuevos métodos `getEstado()`, `estaEnJuego()`, `terminar()` y `terminar(String ganador, TipoGanador tipoGanador)` (valida la coherencia del ganador — individual, equipo o sin ganador — y solo permite `EN_JUEGO → TERMINADO`).
- **`PartidaRepositorio`** y **`CsvPartidaRepositorio`**:
  - Se añaden `Optional<Partida> buscarPorId(int id)` y `void actualizar(Partida partida)`.
  - Lectura compatible con CSV heredados de 7 columnas (tratadas como `TERMINADO`) y escritura con 8 columnas añadiendo `"Estado"`.
- **`PartidaService`** (aplicación):
  - Mantiene el constructor original de 2 repositorios (única fuente de verdad e ID automático único).
  - `Partida iniciarPartida(int juegoId, int numeroParticipantes)` y `iniciarPartida(int juegoId, int numeroParticipantes, LocalDate fecha)`:
    - Bloquea iniciar si el juego está en estado **`Dañado`** o **`Prestado`**.
    - Bloquea iniciar si ya existe otra partida `EN_JUEGO` **del mismo juego** (sí permite partidas en curso de juegos distintos).
    - Valida el rango de participantes del juego y genera el ID automáticamente con `obtenerSiguienteId()`.
  - `Partida terminarPartida(int partidaId, String ganador, TipoGanador tipoGanador)` y `terminarPartidaSinGanador(int partidaId)`: actualizan estado y ganador y persisten en CSV.
  - `EstadoPartida consultarEstadoPartida(int partidaId)`, `Optional<Partida> obtenerPartidaEnJuego(int juegoId)` y `List<Partida> listarPartidasEnJuego()`.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/PartidaRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvPartidaRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java
git status
git commit -m "feat(partidas): añadir estados EN_JUEGO/TERMINADO, reglas y persistencia"
git push -u origin feat/partidas-logica
```

Comprueba en el segundo `git status` que **solo** aparecen esos 5 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/partidas-logica`.
2. Título: `feat: lógica y persistencia de partidas con estado`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Lobna B.**
5. Cuando sea aprobado, haz merge a `main` y **avisa a Younes E** para que haga `git pull origin main` en su rama.
6. Tu revisión pendiente: el PR de **Nasir D** (`docs/acuerdos-y-adr-v2`). Comprueba que los acuerdos A-19..A-21, las reglas 14-16 y `ADR-001-partidas-con-estado.md` reflejan fielmente el diseño final.
