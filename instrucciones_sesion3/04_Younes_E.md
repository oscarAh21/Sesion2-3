# Entrega Sesión 3 — Younes E · Depuración, regresión y pruebas de aceptación

| Dato | Valor |
| --- | --- |
| Rama local | `fix/depuracion-regresion` |
| Revisor de tu PR | **Raghad C** |
| PR que revisas tú | El de **Nasir D** (`refactor/sonarqube-calidad`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion3/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion3/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

```bash
git checkout main && git pull && git checkout -b fix/depuracion-regresion
```

## 2. Informe de depuración del defecto real encontrado

- **Síntoma:** Al iniciar una partida de un juego que no tenía partidas previas (dejándola en estado `EN_JUEGO`, sin terminar) y consultar **"Juegos jugados en el último año"**, el juego aparece listado como jugado a pesar de que la partida sigue en curso.
- **Pasos de reproducción:**
  1. Arrancar la aplicación con `.\mvnw.cmd exec:java` (pestaña **Partidas e Historial**).
  2. Seleccionar el juego `#1 - Catan` (sin partidas previas en `data/partidas.csv`) e iniciar una partida con `3` participantes (queda en estado `En juego`).
  3. Abrir la subpestaña **Juegos jugados en el último año** y pulsar **Consultar juegos jugados en el último año**.
  4. Resultado erróneo: `#1 - Catan` aparece en la tabla aunque ninguna partida suya haya llegado a `Terminado`.
- **Hipótesis:** `PartidaService.consultarJuegosJugadosUltimoAnio(LocalDate)` recorre todas las filas de `partidaRepositorio.obtenerTodas()` comprobando solo el rango de fechas, sin filtrar por `EstadoPartida.TERMINADO`.
- **Causa raíz:** En `PartidaService.java` (línea 149), tras introducir `EstadoPartida.EN_JUEGO` en la v2 y unificar el repositorio CSV, el bucle `for (Partida partida : partidaRepositorio.obtenerTodas())` no descarta las partidas que siguen `EN_JUEGO` (`partida.estaEnJuego()`).
- **Corrección:** Omitir cualquier partida que esté `EN_JUEGO` dentro de `consultarJuegosJugadosUltimoAnio(LocalDate)` para contar únicamente partidas terminadas.

## 3. Archivos a crear y editar (paso a paso)

| Archivo | Acción | Qué se hace |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/RegresionDefectoTest.java` | **Crear archivo nuevo** | Test de regresión que falla antes del fix y pasa después |

### Código completo de `RegresionDefectoTest.java`

```java
package es.uv.is2.juegos;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import es.uv.is2.juegos.aplicacion.PartidaService;
import es.uv.is2.juegos.dominio.Juego;
import es.uv.is2.juegos.dominio.Partida;
import es.uv.is2.juegos.persistencia.CsvJuegoRepositorio;
import es.uv.is2.juegos.persistencia.CsvPartidaRepositorio;
import es.uv.is2.juegos.persistencia.InicializadorDatos;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

/**
 * Prueba de regresión para el defecto:
 * {@link PartidaService#consultarJuegosJugadosUltimoAnio(LocalDate)} incluía
 * partidas en estado EN_JUEGO que todavía no habían terminado.
 *
 * Debe fallar antes de aplicar la corrección en PartidaService y pasar después.
 */
class RegresionDefectoTest {

    @TempDir
    Path tempDir;

    private CsvJuegoRepositorio juegoRepo;
    private PartidaService partidaService;

    @BeforeEach
    void setUp() {
        Path rutaJuegos = tempDir.resolve("juegos.csv");
        Path rutaPartidas = tempDir.resolve("partidas.csv");
        new InicializadorDatos(rutaJuegos, rutaPartidas).inicializarSiNoExisten();
        juegoRepo = new CsvJuegoRepositorio(rutaJuegos);
        partidaService = new PartidaService(juegoRepo, new CsvPartidaRepositorio(rutaPartidas));
    }

    @Test
    void consultarJuegosJugadosUltimoAnioNoDebeIncluirPartidasEnJuego() {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();
        LocalDate hoy = LocalDate.now();

        Partida enCurso = partidaService.iniciarPartida(juego.getId(), juego.getMinJugadores(), hoy);

        // Mientras la partida está EN_JUEGO, el juego no debe figurar como jugado
        List<Juego> jugadosMientrasEnCurso = partidaService.consultarJuegosJugadosUltimoAnio(hoy);
        assertTrue(jugadosMientrasEnCurso.isEmpty(),
                "Una partida EN_JUEGO no debe contarse como juego jugado hasta que termine.");

        // Al terminar la partida, sí debe aparecer
        partidaService.terminarPartidaSinGanador(enCurso.getId());
        List<Juego> jugadosTrasTerminar = partidaService.consultarJuegosJugadosUltimoAnio(hoy);
        assertEquals(1, jugadosTrasTerminar.size());
        assertEquals(juego.getId(), jugadosTrasTerminar.get(0).getId());
    }
}
```
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` | **Editar líneas concretas** | Filtrar partidas `EN_JUEGO` en `consultarJuegosJugadosUltimoAnio` |

### 3.1. Comprobar que el test FALLA antes de corregir el código
Copia `RegresionDefectoTest.java` en `2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/RegresionDefectoTest.java` y ejecuta:

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
.\mvnw.cmd test -Dtest=RegresionDefectoTest
```

Debe fallar en `assertTrue(jugadosMientrasEnCurso.isEmpty(), ...)` confirmando que reproduce el defecto.

### 3.2. Aplicar la corrección quirúrgica en `PartidaService.java`
Archivo: `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java`, método `consultarJuegosJugadosUltimoAnio(LocalDate fechaReferencia)`:

```diff
         LocalDate limiteInferior = fechaReferencia.minusYears(1);
         Set<Integer> idsJugados = new LinkedHashSet<>();
         for (Partida partida : partidaRepositorio.obtenerTodas()) {
+            if (partida.estaEnJuego()) {
+                continue;
+            }
             LocalDate fecha = partida.getFecha();
             if (!fecha.isBefore(limiteInferior) && !fecha.isAfter(fechaReferencia)) {
                 idsJugados.add(partida.getJuegoId());
             }
         }
```

### 3.3. Comprobar que el test PASA tras la corrección

```bash
.\mvnw.cmd test -Dtest=RegresionDefectoTest
```

---

## 4. Guion reproducible de Pruebas de Aceptación (cliente)

> [!NOTE]
> Ejecuta este guion manualmente arrancando `.\mvnw.cmd exec:java` **después** de integrar todos los cambios en `main`, y **repítelo tras la refactorización** de Nasir D para confirmar que no hay regresiones visuales ni funcionales.

| Paso | Pestaña / Pantalla | Datos concretos a introducir | Resultado esperado |
| --- | --- | --- | --- |
| **PA-01** | **Catálogo** | Seleccionar `#1 - Catan` en la tabla | Se muestran los 50 juegos iniciales; no existe búsqueda exacta ni botones residuales; detalle inferior muestra `Sin valoración`. |
| **PA-02** | **Filtros** | Criterio `Nombre` → escribir `cat` → **Aplicar filtro** | Aparece `#1 - Catan` (búsqueda parcial insensible a mayúsculas). |
| **PA-03** | **Filtros** | Criterio `Número mínimo de jugadores` → escribir `0` | Aviso inmediato de validación; al pulsar **Aplicar filtro** se bloquea con mensaje de error. |
| **PA-04** | **Valoraciones** | Seleccionar `#1 - Catan` → elegir `★★★★☆ (4)` → **Asignar valoración** | Muestra `★★★★☆` en la tabla, en *Valoración actual* y en la pestaña **Catálogo**. |
| **PA-05** | **Estados** | Seleccionar `#5 - Dixit` → cambiar a `Dañado` → **Cambiar estado** | Persiste como `Dañado` incluso tras cerrar y volver a abrir la app. |
| **PA-06** | **Partidas e Historial** | En *Iniciar nueva partida*, elegir `#5 - Dixit` (`Dañado`), `4` participantes → **Iniciar partida** | Se bloquea indicando que el juego está en estado `Dañado`. |
| **PA-07** | **Partidas e Historial** | Elegir `#1 - Catan`, `3` participantes, fecha de hoy → **Iniciar partida** | Crea partida con ID automático en estado `En juego` (sin ganador). |
| **PA-08** | **Partidas e Historial** | Intentar iniciar otra partida de `#1 - Catan`; luego iniciar una de `#2` (otro juego `Disponible`) | La 2.ª de `#1 - Catan` se bloquea; la de `#2` sí se inicia en paralelo. |
| **PA-09** | **Partidas e Historial** | Subpestaña **Juegos jugados en el último año** → **Consultar...** | `#1 - Catan` y `#2` **NO** aparecen todavía porque siguen `En juego` (fix verificado). |
| **PA-10** | **Partidas e Historial** | Seleccionar la partida `En juego` de `#1 - Catan` → **Consultar estado** → **Terminar partida** → ganador `"Oscar"`, tipo `Individual` | Muestra `En juego`, pasa a `Terminado` con ganador `"Oscar"` (`Individual`), y `#1 - Catan` ya aparece en **Juegos jugados en el último año**. |

### Tabla detallada estilo PR3 — Comprobación Antes vs. Después del arreglo (`RegresionDefectoTest`)

| Caso | Escenario / Entrada | Esperado | Antes de corregir (Observado y C/F) | Después de corregir (Observado y C/F) |
| --- | --- | --- | --- | --- |
| **R1 (Regresión)** | Juego #1 sin partidas previas; `iniciarPartida(1, min, hoy)` (estado `EN_JUEGO`) y llamada a `consultarJuegosJugadosUltimoAnio(hoy)` | Lista vacía (`[]`): una partida `EN_JUEGO` no debe contarse aún como juego jugado | Devuelve `[#1 - Catan]` (`size=1`); falla `assertTrue(jugadosMientrasEnCurso.isEmpty())` → **F** | Devuelve lista vacía `[]` → **C** |
| **R2 (Control)** | Tras `R1`, llamar a `terminarPartidaSinGanador(enCurso.getId())` (pasa a `TERMINADO`) y volver a llamar a `consultarJuegosJugadosUltimoAnio(hoy)` | Lista con 1 elemento (`[#1 - Catan]`) | Devuelve `[#1 - Catan]` (`size=1`) → **C** | Devuelve `[#1 - Catan]` (`size=1`) → **C** |

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/RegresionDefectoTest.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java
git status
git commit -m "fix(partidas): excluir partidas EN_JUEGO de juegos jugados el último año"
git push -u origin fix/depuracion-regresion
```

## 6. Pull Request y orden de merge

1. Abre PR `fix/depuracion-regresion` → `main`.
2. **Reviewers → Raghad C.**
3. **Orden de merge:** debe integrarse en `main` **antes** de que **Nasir D** aplique su refactorización y lance el análisis final de SonarQube + Release `v3.0`.
4. **Tu revisión pendiente:** el PR de **Nasir D** (`refactor/sonarqube-calidad`). Comprueba que la refactorización no rompe ningún test (`.\mvnw.cmd test`) y que `README.md` reproduce la compilación, tests y ejecución sin pasos implícitos.
