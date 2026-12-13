# Entrega Sesión 2 — Raghad C · Lógica de partidas con estado

| Dato | Valor |
| --- | --- |
| Rama local | `feat/partidas-logica` |
| Tarea | Añadir estados `EN_JUEGO` / `TERMINADO` a `Partida`, almacenamiento en memoria y regla que impide iniciar una partida si ya hay otra `EN_JUEGO` |
| Revisor de tu PR | **Lobna B** |
| PR que revisas tú | El de **Nasir D** (`docs/acuerdos-y-adr-v2`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Lo más seguro es tenerla **fuera** de la carpeta del repositorio (p. ej. en el Escritorio). Si la tienes dentro, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!IMPORTANT]
> **Orden de merge:** **Tú (Raghad C) debes hacer merge a `main` ANTES que Younes E (`feat/partidas-consola`).** La interfaz de Younes llama directamente a tus métodos (`iniciarPartida`, `terminarPartida`, `consultarEstadoPartida`, `obtenerPartidaEnJuego`, `listarPartidasConEstado`) y usa el enum `EstadoPartida`. Avisa a Younes en cuanto tu PR esté fusionado en `main`.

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
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/PartidaEnMemoriaRepositorio.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/PartidaEnMemoriaRepositorio.java` | **Crear archivo nuevo** |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` | Reemplazar archivo existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/Main.java` | `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/Main.java` | Reemplazar archivo existente |

## 3. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

## 4. Qué cambió (para defenderlo y para la descripción del PR)

- **`EstadoPartida`** (nuevo enum en `dominio`): valores `EN_JUEGO("En juego")` y `TERMINADO("Terminado")`, siguiendo el mismo patrón que `EstadoJuego` (`getEtiqueta()`, `fromTexto(String)`, `toString()`).
- **`Partida`** (dominio):
  - Se añade el atributo `estado` (`EstadoPartida`).
  - Se mantiene el constructor original de 6 parámetros (asigna `TERMINADO`), garantizando compatibilidad total con el historial CSV (`CsvPartidaRepositorio`).
  - Nuevo constructor de 7 parámetros que acepta `EstadoPartida`. Regla de invariante: una partida `EN_JUEGO` no puede tener ganador.
  - Nuevos métodos: `getEstado()`, `estaEnJuego()` y `terminar()` (solo permite `EN_JUEGO → TERMINADO`; lanza `ValidacionException` si ya estaba terminada).
- **`PartidaEnMemoriaRepositorio`** (nueva clase en `persistencia`): implementa la interfaz existente `PartidaRepositorio` guardando las partidas con estado en una `ArrayList` en memoria.
- **`PartidaService`** (aplicación):
  - El constructor recibe ahora 3 repositorios: `(JuegoRepositorio, PartidaRepositorio, PartidaRepositorio partidaConEstadoRepositorio)`.
  - Nuevos métodos (contrato consumido por Younes E):
    - `Partida iniciarPartida(int juegoId, int numeroParticipantes)` — valida que **no exista otra partida `EN_JUEGO`**, valida juego y rango de participantes, y crea la partida en `EN_JUEGO`.
    - `Partida terminarPartida(int partidaId)` — pasa la partida a `TERMINADO`.
    - `EstadoPartida consultarEstadoPartida(int partidaId)` — devuelve `EN_JUEGO` o `TERMINADO`.
    - `Optional<Partida> obtenerPartidaEnJuego()`
    - `boolean hayPartidaEnJuego()`
    - `List<Partida> listarPartidasConEstado()`
- **`Main`**: instancia `PartidaEnMemoriaRepositorio` y lo inyecta en `PartidaService`.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/PartidaEnMemoriaRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/Main.java
git status
git commit -m "feat(partidas): añadir estados EN_JUEGO/TERMINADO y almacenamiento en memoria"
git push -u origin feat/partidas-logica
```

Comprueba en el segundo `git status` que **solo** aparecen esos 5 archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/partidas-logica`.
2. Título: `feat: lógica de partidas con estado (EN_JUEGO / TERMINADO)`.
3. Descripción: copia el apartado 4.
4. **Reviewers → Lobna B.**
5. Cuando sea aprobado, haz merge a `main` y **avisa a Younes E** para que haga `git pull origin main` en su rama.
6. Tu revisión pendiente: el PR de **Nasir D** (`docs/acuerdos-y-adr-v2`). Comprueba que la tabla de acuerdos incluye A-19, A-20 y A-21 y que `ADR-001-partidas-con-estado.md` refleja fielmente tu diseño.
