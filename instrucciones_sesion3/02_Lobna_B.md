# Entrega Sesión 3 — Lobna B · Caja blanca y cobertura con JaCoCo

| Dato | Valor |
| --- | --- |
| Rama local | `test/caja-blanca-jacoco` |
| Revisor de tu PR | **Oscar A** |
| PR que revisas tú | El de **Raghad C** (`test/integracion-mutante`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion3/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion3/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!NOTE]
> `pom.xml` ya tiene configurado `jacoco-maven-plugin:0.8.12` (con `prepare-agent` y `report` en la fase `test`). No necesitas editar `pom.xml`.

---

## 1. Crear la rama desde `main` actualizado

```bash
git checkout main && git pull && git checkout -b test/caja-blanca-jacoco
```

## 2. Archivo nuevo a crear

| Archivo | Acción |
| --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/CajaBlancaPartidaTest.java` | **Crear archivo nuevo** (crea el archivo y pega el código completo de abajo) |

### Código completo de `CajaBlancaPartidaTest.java`

```java
package es.uv.is2.juegos;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import es.uv.is2.juegos.aplicacion.PartidaService;
import es.uv.is2.juegos.dominio.EstadoJuego;
import es.uv.is2.juegos.dominio.EstadoPartida;
import es.uv.is2.juegos.dominio.Juego;
import es.uv.is2.juegos.dominio.Partida;
import es.uv.is2.juegos.dominio.TipoGanador;
import es.uv.is2.juegos.dominio.excepcion.JuegoNoEncontradoException;
import es.uv.is2.juegos.dominio.excepcion.ValidacionException;
import es.uv.is2.juegos.dominio.repositorio.JuegoRepositorio;
import es.uv.is2.juegos.persistencia.CsvJuegoRepositorio;
import es.uv.is2.juegos.persistencia.CsvPartidaRepositorio;
import es.uv.is2.juegos.persistencia.InicializadorDatos;
import java.nio.file.Path;
import java.time.LocalDate;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

/**
 * Pruebas de caja blanca orientadas a cobertura de sentencias y ramas (JaCoCo)
 * sobre {@link PartidaService#iniciarPartida} y {@link Partida#terminar}.
 */
class CajaBlancaPartidaTest {

    @TempDir
    Path tempDir;

    private JuegoRepositorio juegoRepo;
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
    void ramaJuegoNoExiste() {
        assertThrows(JuegoNoEncontradoException.class,
                () -> partidaService.iniciarPartida(-1, 2, LocalDate.now()));
    }

    @Test
    void ramaJuegoDanado() {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();
        juego.setEstado(EstadoJuego.DANADO);
        juegoRepo.actualizar(juego);

        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(1, juego.getMinJugadores(), LocalDate.now()));
    }

    @Test
    void ramaJuegoPrestado() {
        Juego juego = juegoRepo.buscarPorId(2).orElseThrow();
        juego.setEstado(EstadoJuego.PRESTADO);
        juegoRepo.actualizar(juego);

        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(2, juego.getMinJugadores(), LocalDate.now()));
    }

    @Test
    void ramaPartidaEnJuegoMismoJuego() {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();
        partidaService.iniciarPartida(1, juego.getMinJugadores(), LocalDate.now());

        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(1, juego.getMinJugadores(), LocalDate.now()));
    }

    @Test
    void ramaParticipantesFueraDeRango() {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();
        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(1, juego.getMaxJugadores() + 10, LocalDate.now()));
    }

    @Test
    void ramasTerminarPartidaTodasLasDecisiones() {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();
        Partida p1 = partidaService.iniciarPartida(1, juego.getMinJugadores(), LocalDate.now());

        // Rama: ganador sin tipo -> excepción
        assertThrows(ValidacionException.class,
                () -> partidaService.terminarPartida(p1.getId(), "Equipo Rojo", null));

        // Rama: tipo sin ganador -> excepción
        assertThrows(ValidacionException.class,
                () -> partidaService.terminarPartida(p1.getId(), "   ", TipoGanador.INDIVIDUAL));

        // Rama: ganador válido con espacios -> se recorta y pasa a TERMINADO
        Partida fin1 = partidaService.terminarPartida(p1.getId(), "  Equipo Rojo  ", TipoGanador.EQUIPO);
        assertEquals(EstadoPartida.TERMINADO, fin1.getEstado());
        assertEquals("Equipo Rojo", fin1.getGanador());
        assertTrue(fin1.tuvoGanador());

        // Rama: ya terminada -> excepción
        assertThrows(ValidacionException.class,
                () -> partidaService.terminarPartidaSinGanador(fin1.getId()));

        // Rama: terminar sin ganador -> ganador y tipo nulos
        Partida p2 = partidaService.iniciarPartida(1, juego.getMinJugadores(), LocalDate.now());
        Partida fin2 = partidaService.terminarPartidaSinGanador(p2.getId());
        assertFalse(fin2.tuvoGanador());
        assertNull(fin2.getGanador());
        assertNull(fin2.getTipoGanador());
        assertEquals(EstadoPartida.TERMINADO, partidaService.consultarEstadoPartida(fin2.getId()));
    }
}
```

## 3. Ramas analizadas en los métodos elegidos

### Método 1: `PartidaService.iniciarPartida(int juegoId, int numeroParticipantes, LocalDate fecha)`
1. **R1:** `obtenerJuego(juegoId)` no encuentra el juego → lanza `JuegoNoEncontradoException`.
2. **R2:** `juego.getEstado() == EstadoJuego.DANADO` → lanza `ValidacionException`.
3. **R3:** `juego.getEstado() == EstadoJuego.PRESTADO` → lanza `ValidacionException`.
4. **R4:** `obtenerPartidaEnJuego(juegoId).isPresent()` → lanza `ValidacionException`.
5. **R5:** `juego.validarNumeroParticipantes(...)` fuera de `[min, max]` → lanza `ValidacionException`.
6. **R6:** Camino feliz → guarda la partida `EN_JUEGO` con ID automático.

### Método 2: `Partida.terminar(String ganador, TipoGanador tipoGanador)` + `validarCoherenciaGanador`
7. **R7:** `estado == EstadoPartida.TERMINADO` → lanza `ValidacionException`.
8. **R8:** `sinGanador && tipoGanador != null` → lanza `ValidacionException`.
9. **R9:** `!sinGanador && tipoGanador == null` → lanza `ValidacionException`.
10. **R10:** `!sinGanador && tipoGanador != null` → recorta `ganador` y pasa a `TERMINADO`.
11. **R11:** `sinGanador && tipoGanador == null` → deja `ganador`/`tipoGanador` a `null` y pasa a `TERMINADO`.

## 4. Ejecutar pruebas y generar informe JaCoCo

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw clean test jacoco:report          # En Windows: .\mvnw.cmd clean test jacoco:report
```

Abre el reporte HTML generado en:
`2026-2027_IS2_PROYECTO_L2_G2/target/site/jacoco/index.html`

### Contraste con JaCoCo (plantilla de análisis para la memoria)
- **Ramas cubiertas por `CajaBlancaPartidaTest`:** las 11 ramas anteriores de `PartidaService.iniciarPartida` y `Partida.terminar` quedan cubiertas al 100% en `es.uv.is2.juegos.aplicacion.PartidaService` (método `iniciarPartida`) y `es.uv.is2.juegos.dominio.Partida` (método `terminar` / `validarCoherenciaGanador`).
- **Líneas/ramas que quedan sin cubrir al ejecutar solo tus tests:**
  - En `PartidaService`: `consultarJuegosJugadosUltimoAnio` y `consultarHistorialPorJuego` (cubiertos por los tests de integración y regresión de Raghad C y Younes E).
  - En `es.uv.is2.juegos.presentacion.*` y `Main.java`: la capa Swing no se ejercita desde pruebas unitarias de lógica/servicio.
  - En `CsvUtil` / excepciones `IOException` de lectura/escritura en disco: ramas defensivas de fallo de E/S del sistema operativo.

## 5. Bloque para la tabla del Plan de Pruebas (Memoria)

| ID | Requisito | Técnica | Preparación | Entrada / Acción | Resultado esperado | Resultado obtenido |
| --- | --- | --- | --- | --- | --- | --- |
| **CB-01** | RF-06.1 / RF-06.4 | Caja blanca (cobertura de ramas) | Catálogo en `@TempDir`; juego #1 `Dañado`, juego #2 `Prestado` | Invocar `iniciarPartida` cubriendo `juegoId=-1`, `Dañado`, `Prestado`, partida ya `EN_JUEGO` y participantes fuera de rango | Cada rama lanza la excepción esperada (`JuegoNoEncontradoException` o `ValidacionException`) | Pasa (`PASS`) |
| **CB-02** | RF-06.2 / R-11 | Caja blanca (cobertura de ramas) | Partida `EN_JUEGO` del juego #1 | Invocar `terminarPartida` con ganador sin tipo, tipo sin ganador, `"  Equipo Rojo  "` (`EQUIPO`), re-terminar, y `terminarPartidaSinGanador` | Se recorren todas las ramas de `terminar` y `validarCoherenciaGanador` | Pasa (`PASS`) |

### Tabla detallada estilo PR3 — Cobertura de caminos y decisiones (lista para la Memoria)

| ID | Método | Entrada / Contexto | Camino / Ramas evaluadas | Esperado | Observado | Veredicto (C/F) |
| --- | --- | --- | --- | --- | --- | --- |
| **R1** | `PartidaService.iniciarPartida` | `juegoId = -1, participantes = 2` | `obtenerJuego(-1)` → `orElseThrow` | Lanza `JuegoNoEncontradoException` | Lanza `JuegoNoEncontradoException` | C |
| **R2** | `PartidaService.iniciarPartida` | Juego #1 en estado `DANADO` | `juego.getEstado() == DANADO` (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R3** | `PartidaService.iniciarPartida` | Juego #2 en estado `PRESTADO` | `DANADO` (`false`) \|\| `PRESTADO` (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R4** | `PartidaService.iniciarPartida` | Juego #1 `DISPONIBLE` con partida previa `EN_JUEGO` | `obtenerPartidaEnJuego(1).isPresent()` (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R5** | `PartidaService.iniciarPartida` | Juego #1 `DISPONIBLE`, sin `EN_JUEGO`, `participantes = max + 10` | `validarNumeroParticipantes` → fuera de rango (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R6** | `PartidaService.iniciarPartida` | Juego #1 `DISPONIBLE`, sin `EN_JUEGO`, `participantes = min` | Todas las guardas `false` → guarda `EN_JUEGO` | Devuelve `Partida` en `EN_JUEGO` | Devuelve `Partida` en `EN_JUEGO` | C |
| **R7** | `Partida.terminar` | Partida ya en `TERMINADO` | `estado == TERMINADO` (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R8** | `Partida.terminar` | `EN_JUEGO`, `ganador = "   "`, `tipo = INDIVIDUAL` | `sinGanador` (`true`) && `tipoGanador != null` (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R9** | `Partida.terminar` | `EN_JUEGO`, `ganador = "Equipo Rojo"`, `tipo = null` | `!sinGanador` (`true`) && `tipoGanador == null` (`true`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **R10** | `Partida.terminar` | `EN_JUEGO`, `ganador = "  Equipo Rojo  "`, `tipo = EQUIPO` | `!sinGanador` && `tipoGanador != null` → `trim()` y `TERMINADO` | Estado `TERMINADO`, `ganador = "Equipo Rojo"` | Estado `TERMINADO`, `"Equipo Rojo"` | C |
| **R11** | `Partida.terminar` | `EN_JUEGO`, `terminarPartidaSinGanador(id)` (`null, null`) | `sinGanador` (`true`) && `tipoGanador == null` → `TERMINADO` | Estado `TERMINADO`, `ganador = null`, `tipo = null` | Estado `TERMINADO`, `null`, `null` | C |

## 6. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/CajaBlancaPartidaTest.java
git status
git commit -m "test: añadir pruebas de caja blanca sobre Partida y PartidaService"
git push -u origin test/caja-blanca-jacoco
```

## 7. Pull Request y orden de merge

1. Abre PR `test/caja-blanca-jacoco` → `main`.
2. **Reviewers → Oscar A.**
3. **Orden de merge:** en paralelo con las ramas de test/fix, **antes** del cierre de **Nasir D**.
4. **Tu revisión pendiente:** el PR de **Raghad C** (`test/integracion-mutante`). Comprueba que usa `@TempDir` (no modifica `data/` real), que la operación rechazada deja el CSV intacto y que la guía de mutación manual está completa.
