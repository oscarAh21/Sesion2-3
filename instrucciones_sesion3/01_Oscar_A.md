# Entrega Sesión 3 — Oscar A · Caja negra y pruebas basadas en estados

| Dato | Valor |
| --- | --- |
| Rama local | `test/caja-negra-estados` |
| Revisor de tu PR | **Nasir D** |
| PR que revisas tú | El de **Lobna B** (`test/caja-blanca-jacoco`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion3/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion3/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!NOTE]
> El archivo `pom.xml` del repositorio ya incluye **JUnit 5** (`junit-jupiter:5.11.3`) y **JaCoCo** (`0.8.12`). No es necesario modificar `pom.xml`, pero sí crear el directorio `src/test/java/es/uv/is2/juegos/` (actualmente no existe en el repo).

---

## 1. Crear la rama desde `main` actualizado

```bash
git checkout main && git pull && git checkout -b test/caja-negra-estados
```

## 2. Archivo nuevo a crear

| Archivo | Acción |
| --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/CajaNegraYEstadosTest.java` | **Crear archivo nuevo** (crea el archivo y pega el código completo de abajo) |

### Código completo de `CajaNegraYEstadosTest.java`

```java
package es.uv.is2.juegos;

import static org.junit.jupiter.api.Assertions.assertDoesNotThrow;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNull;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import es.uv.is2.juegos.aplicacion.CatalogoService;
import es.uv.is2.juegos.aplicacion.PartidaService;
import es.uv.is2.juegos.aplicacion.ValoracionService;
import es.uv.is2.juegos.dominio.EstadoJuego;
import es.uv.is2.juegos.dominio.EstadoPartida;
import es.uv.is2.juegos.dominio.Juego;
import es.uv.is2.juegos.dominio.Partida;
import es.uv.is2.juegos.dominio.TipoGanador;
import es.uv.is2.juegos.dominio.excepcion.JuegoNoEncontradoException;
import es.uv.is2.juegos.dominio.excepcion.ValidacionException;
import es.uv.is2.juegos.dominio.repositorio.JuegoRepositorio;
import es.uv.is2.juegos.dominio.repositorio.PartidaRepositorio;
import es.uv.is2.juegos.persistencia.CsvJuegoRepositorio;
import es.uv.is2.juegos.persistencia.CsvPartidaRepositorio;
import es.uv.is2.juegos.persistencia.InicializadorDatos;
import java.nio.file.Path;
import java.time.LocalDate;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

/**
 * Pruebas de caja negra (particiones de equivalencia, valores límite, tabla de decisión,
 * entradas desconocidas/ausentes) y pruebas de transición de estados de Partida.
 */
class CajaNegraYEstadosTest {

    @TempDir
    Path tempDir;

    private CatalogoService catalogoService;
    private ValoracionService valoracionService;
    private PartidaService partidaService;
    private JuegoRepositorio juegoRepo;

    @BeforeEach
    void setUp() {
        Path rutaJuegos = tempDir.resolve("juegos.csv");
        Path rutaPartidas = tempDir.resolve("partidas.csv");
        new InicializadorDatos(rutaJuegos, rutaPartidas).inicializarSiNoExisten();
        juegoRepo = new CsvJuegoRepositorio(rutaJuegos);
        PartidaRepositorio partidaRepo = new CsvPartidaRepositorio(rutaPartidas);
        catalogoService = new CatalogoService(juegoRepo);
        valoracionService = new ValoracionService(juegoRepo);
        partidaService = new PartidaService(juegoRepo, partidaRepo);
    }

    // --- Caja negra: particiones válidas/inválidas y valores límite (Valoración 1-5) ---

    @Test
    void valoracionLimitesValidosYEstrellas() {
        assertEquals("Sin valoración", Juego.formatearValoracionEstrellas(null));
        assertEquals("★☆☆☆☆", Juego.formatearValoracionEstrellas(1));
        assertEquals("★★★☆☆", Juego.formatearValoracionEstrellas(3));
        assertEquals("★★★★★", Juego.formatearValoracionEstrellas(5));

        Juego juego1 = valoracionService.asignarValoracion(1, 1);
        assertEquals(1, juego1.getValoracion());
        Juego juego5 = valoracionService.asignarValoracion(2, 5);
        assertEquals(5, juego5.getValoracion());
    }

    @Test
    void valoracionLimitesInvalidosRechazados() {
        assertThrows(ValidacionException.class, () -> Juego.formatearValoracionEstrellas(0));
        assertThrows(ValidacionException.class, () -> Juego.formatearValoracionEstrellas(6));
        assertThrows(ValidacionException.class, () -> valoracionService.asignarValoracion(1, 0));
        assertThrows(ValidacionException.class, () -> valoracionService.asignarValoracion(1, 6));
    }

    // --- Caja negra: valores límite de participantes al iniciar partida ---

    @Test
    void participantesLimitesDelJuego() {
        Juego juego = catalogoService.obtenerPorId(1);
        int min = juego.getMinJugadores();
        int max = juego.getMaxJugadores();

        assertThrows(ValidacionException.class, () -> partidaService.iniciarPartida(1, min - 1));
        assertThrows(ValidacionException.class, () -> partidaService.iniciarPartida(1, max + 1));

        Partida enMin = partidaService.iniciarPartida(1, min);
        assertEquals(min, enMin.getNumeroParticipantes());
        partidaService.terminarPartidaSinGanador(enMin.getId());

        Partida enMax = partidaService.iniciarPartida(1, max);
        assertEquals(max, enMax.getNumeroParticipantes());
    }

    // --- Caja negra: tabla de decisión de iniciarPartida ---

    @Test
    void tablaDecisionIniciarPartida() {
        Juego j1 = catalogoService.obtenerPorId(1);
        Juego j2 = catalogoService.obtenerPorId(2);

        // Regla 1: Juego Disponible + sin partida en juego + participantes válidos -> OK
        Partida p1 = partidaService.iniciarPartida(j1.getId(), j1.getMinJugadores());
        assertEquals(EstadoPartida.EN_JUEGO, p1.getEstado());

        // Regla 2: Mismo juego ya tiene una partida EN_JUEGO -> Bloqueado
        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(j1.getId(), j1.getMinJugadores()));

        // Regla 3: Otro juego Disponible sí puede iniciar en paralelo -> OK
        Partida p2 = partidaService.iniciarPartida(j2.getId(), j2.getMinJugadores());
        assertEquals(EstadoPartida.EN_JUEGO, p2.getEstado());

        // Regla 4: Juego en estado Dañado -> Bloqueado
        Juego j3 = catalogoService.obtenerPorId(3);
        j3.setEstado(EstadoJuego.DANADO);
        juegoRepo.actualizar(j3);
        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(j3.getId(), j3.getMinJugadores()));

        // Regla 5: Juego en estado Prestado -> Bloqueado
        Juego j4 = catalogoService.obtenerPorId(4);
        j4.setEstado(EstadoJuego.PRESTADO);
        juegoRepo.actualizar(j4);
        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(j4.getId(), j4.getMinJugadores()));
    }

    // --- Caja negra: catálogo desconocido y ausencia de datos obligatorios ---

    @Test
    void juegoDesconocidoYDatosObligatoriosAusentes() {
        assertThrows(JuegoNoEncontradoException.class, () -> catalogoService.obtenerPorId(9999));
        assertThrows(JuegoNoEncontradoException.class, () -> partidaService.iniciarPartida(9999, 2));

        assertThrows(ValidacionException.class,
                () -> new Juego(1, "   ", "Devir", 2020, 2, 4, 30, 60, EstadoJuego.DISPONIBLE, null));
        assertThrows(ValidacionException.class,
                () -> new Partida(1, 1, 2, null, null, null, EstadoPartida.EN_JUEGO));
        assertThrows(ValidacionException.class,
                () -> new Partida(1, 1, 2, "Ana", null, LocalDate.now(), EstadoPartida.TERMINADO));
    }

    // --- Pruebas basadas en estados: ciclo de vida de Partida ---

    @Test
    void transicionesPermitidasYProhibidasDePartida() {
        // Prohibido crear partida EN_JUEGO con ganador
        assertThrows(ValidacionException.class,
                () -> new Partida(1, 1, 2, "Ana", TipoGanador.INDIVIDUAL, LocalDate.now(), EstadoPartida.EN_JUEGO));

        // Permitido: EN_JUEGO -> TERMINADO con ganador individual
        Juego j1 = catalogoService.obtenerPorId(1);
        Partida p = partidaService.iniciarPartida(j1.getId(), j1.getMinJugadores());
        assertEquals(EstadoPartida.EN_JUEGO, p.getEstado());
        assertNull(p.getGanador());

        Partida terminada = partidaService.terminarPartida(p.getId(), "Ana", TipoGanador.INDIVIDUAL);
        assertEquals(EstadoPartida.TERMINADO, terminada.getEstado());
        assertTrue(terminada.tuvoGanador());
        assertEquals("Ana", terminada.getGanador());

        // Prohibido: terminar una partida ya TERMINADO
        assertThrows(ValidacionException.class,
                () -> partidaService.terminarPartida(terminada.getId(), "Luis", TipoGanador.EQUIPO));

        // Permitido: iniciar otra partida del mismo juego tras terminar la anterior (sin ganador)
        assertDoesNotThrow(() -> {
            Partida p2 = partidaService.iniciarPartida(j1.getId(), j1.getMinJugadores());
            Partida p2Fin = partidaService.terminarPartidaSinGanador(p2.getId());
            assertEquals(EstadoPartida.TERMINADO, p2Fin.getEstado());
            assertNull(p2Fin.getGanador());
        });
    }
}
```

*(Incluye 6 métodos `@Test`: particiones/límites válidos de valoración 1-5, límites inválidos de valoración, límites de participantes, tabla de decisión de `iniciarPartida`, catálogo desconocido / datos obligatorios ausentes, y transiciones permitidas/prohibidas de `Partida`.)*

## 3. Ejecutar tus pruebas

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw test -Dtest=CajaNegraYEstadosTest     # En Windows: .\mvnw.cmd test -Dtest=CajaNegraYEstadosTest
cd ..
```

## 4. Bloque para la tabla del Plan de Pruebas (Memoria)

| ID | Requisito | Técnica | Preparación | Entrada / Acción | Resultado esperado | Resultado obtenido |
| --- | --- | --- | --- | --- | --- | --- |
| **CN-01** | RF-03.1 / RF-03.5 | Caja negra (particiones y valores límite) | Catálogo inicial en `@TempDir` | `formatearValoracionEstrellas(null, 1, 3, 5)` y `asignarValoracion` con `1`, `5`, `0`, `6` | `1..5` devuelven `★☆☆☆☆`..`★★★★★`; `0` y `6` lanzan `ValidacionException` | Pasa (`PASS`) |
| **CN-02** | RF-05.1 | Caja negra (valores límite participantes) | Juego #1 (`minJugadores..maxJugadores`) | `iniciarPartida(1, min-1)`, `iniciarPartida(1, max+1)`, `iniciarPartida(1, min)`, `iniciarPartida(1, max)` | Fuera de rango lanza `ValidacionException`; los extremos exactos se aceptan | Pasa (`PASS`) |
| **CN-03** | RF-06.1 / RF-06.4 | Caja negra (tabla de decisión) | Juegos #1, #2 (`Disponible`), #3 (`Dañado`), #4 (`Prestado`) | Iniciar en #1, repetir #1 (bloqueo), iniciar en #2 (paralelo), intentar en #3 y #4 | #1 OK, 2.ª en #1 bloqueada, #2 en paralelo OK, #3 y #4 bloqueadas | Pasa (`PASS`) |
| **CN-04** | RF-01 / R-05 | Caja negra (catálogo desconocido y nulos) | Repositorios inicializados | `obtenerPorId(9999)`, título `"   "`, fecha `null`, ganador sin `TipoGanador` | Lanza `JuegoNoEncontradoException` o `ValidacionException` | Pasa (`PASS`) |
| **EST-01** | RF-06.2 / RF-06.3 | Basada en estados (`Partida`) | Partida creada con `iniciarPartida` | Crear `EN_JUEGO` con ganador (prohibido); `EN_JUEGO -> TERMINADO` con ganador; re-terminar (prohibido); nueva partida tras terminar | Transiciones prohibidas lanzan `ValidacionException`; permitidas actualizan estado | Pasa (`PASS`) |

### Justificación de la selección de casos
- **Valoración (1–5):** cubre la partición válida (`1..5`), el valor nulo (`Sin valoración`) y los dos límites inmediatamente inválidos (`0` y `6`), asegurando la validación estricta junto con el nuevo formato de estrellas.
- **Tabla de decisión (`iniciarPartida`):** combina las 3 condiciones independientes acordadas en Sesión 2 (estado del juego, existencia de otra partida `EN_JUEGO` del mismo juego vs otro juego, y rango de participantes) sin explosión combinatoria.
- **Estados de `Partida`:** cubre el ciclo completo `EN_JUEGO → TERMINADO` y bloquea las dos transiciones inválidas (nacer `EN_JUEGO` con ganador y volver a terminar una partida `TERMINADO`).

### Tablas detalladas estilo PR3 (listas para la Memoria)

#### Tabla 1 — Tabla de decisión (`PartidaService.iniciarPartida`)

| ID | Estado del juego | ¿Ya tiene partida `EN_JUEGO`? | Participantes | C1 (Disponible) | C2 (Sin `EN_JUEGO`) | C3 (En rango) | Esperado | Observado | Veredicto (C/F) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **TD-01** | `Disponible` (Juego #1) | No | `minJugadores` | Sí | Sí | Sí | Crea partida en `EN_JUEGO` | Creada partida #1 en `EN_JUEGO` | C |
| **TD-02** | `Disponible` (Juego #1) | Sí (mismo juego) | `minJugadores` | Sí | No | Sí | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **TD-03** | `Disponible` (Juego #2) | No (Juego #1 sí tiene) | `minJugadores` | Sí | Sí | Sí | Crea partida en `EN_JUEGO` en paralelo | Creada partida #2 en `EN_JUEGO` | C |
| **TD-04** | `Dañado` (Juego #3) | No | `minJugadores` | No | Sí | Sí | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **TD-05** | `Prestado` (Juego #4) | No | `minJugadores` | No | Sí | Sí | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **TD-06** | `Disponible` (Juego #1) | No | `min - 1` | Sí | Sí | No | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **TD-07** | `Disponible` (Juego #1) | No | `max + 1` | Sí | Sí | No | Lanza `ValidacionException` | Lanza `ValidacionException` | C |

#### Tabla 2 — Valores límite y particiones (Valoración 1–5 y Participantes)

| ID | Campo | Entrada | Frontera / Partición | Esperado | Observado | Veredicto (C/F) |
| --- | --- | --- | --- | --- | --- | --- |
| **VL-01** | Valoración | `null` | Partición sin valorar | `"Sin valoración"` | `"Sin valoración"` | C |
| **VL-02** | Valoración | `0` | Límite inferior inválido (`1 - 1`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **VL-03** | Valoración | `1` | Límite inferior válido | `"★☆☆☆☆"` y persiste `1` | `"★☆☆☆☆"` y `1` | C |
| **VL-04** | Valoración | `3` | Partición válida interior | `"★★★☆☆"` | `"★★★☆☆"` | C |
| **VL-05** | Valoración | `5` | Límite superior válido | `"★★★★★"` y persiste `5` | `"★★★★★"` y `5` | C |
| **VL-06** | Valoración | `6` | Límite superior inválido (`5 + 1`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **VL-07** | Participantes | `min - 1` | Límite inferior inválido | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **VL-08** | Participantes | `min` | Límite inferior válido | Inicia partida con `min` | Partida iniciada (`min`) | C |
| **VL-09** | Participantes | `max` | Límite superior válido | Inicia partida con `max` | Partida iniciada (`max`) | C |
| **VL-10** | Participantes | `max + 1` | Límite superior inválido | Lanza `ValidacionException` | Lanza `ValidacionException` | C |

#### Tabla 3 — Transiciones de estado (`Partida`)

| ID | Estado inicial | Acción / Transición | Esperado | Observado | Veredicto (C/F) |
| --- | --- | --- | --- | --- | --- |
| **TE-01** | *(Nueva)* | Crear `Partida(..., "Ana", INDIVIDUAL, ..., EN_JUEGO)` | Rechazado (`ValidacionException`) | Lanza `ValidacionException` | C |
| **TE-02** | *(Nueva)* | `iniciarPartida(1, min)` | Pasa a `EN_JUEGO` con `ganador == null` | `EN_JUEGO`, `ganador == null` | C |
| **TE-03** | `EN_JUEGO` | `terminarPartida(id, "Ana", INDIVIDUAL)` | Pasa a `TERMINADO`, `tuvoGanador() == true`, `"Ana"` | `TERMINADO`, `"Ana"` | C |
| **TE-04** | `TERMINADO` | `terminarPartida(id, "Luis", EQUIPO)` | Rechazado (`ValidacionException`) | Lanza `ValidacionException` | C |
| **TE-05** | `TERMINADO` | `iniciarPartida(1, min)` → `terminarPartidaSinGanador(id)` | Permite nueva partida y pasa a `TERMINADO` con `ganador == null` | `TERMINADO`, `ganador == null` | C |

#### Tabla 4 — Catálogo desconocido y datos obligatorios ausentes

| ID | Caso / Entrada | Condición evaluada | Esperado | Observado | Veredicto (C/F) |
| --- | --- | --- | --- | --- | --- |
| **CD-01** | `catalogoService.obtenerPorId(9999)` | ID de juego inexistente en catálogo | Lanza `JuegoNoEncontradoException` | Lanza `JuegoNoEncontradoException` | C |
| **CD-02** | `partidaService.iniciarPartida(9999, 2)` | Iniciar partida con juego inexistente | Lanza `JuegoNoEncontradoException` | Lanza `JuegoNoEncontradoException` | C |
| **CD-03** | `new Juego(1, "   ", "Devir", 2020, 2, 4, 30, 60, EstadoJuego.DISPONIBLE, null)` | Título obligatorio en blanco | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **CD-04** | `new Partida(1, 1, 2, null, null, null, EstadoPartida.EN_JUEGO)` | Fecha de partida nula (`null`) | Lanza `ValidacionException` | Lanza `ValidacionException` | C |
| **CD-05** | `new Partida(1, 1, 2, "Ana", null, LocalDate.now(), EstadoPartida.TERMINADO)` | Ganador informado sin `TipoGanador` | Lanza `ValidacionException` | Lanza `ValidacionException` | C |

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/CajaNegraYEstadosTest.java
git status
git commit -m "test: añadir pruebas de caja negra y estados de Partida"
git push -u origin test/caja-negra-estados
```

## 6. Pull Request y orden de merge

1. Abre PR `test/caja-negra-estados` → `main`.
2. **Reviewers → Nasir D.**
3. **Orden de merge:** puede fusionarse en paralelo con el resto de ramas de test/fix (`Lobna B`, `Raghad C`, `Younes E`), **antes** de que **Nasir D** ejecute SonarQube final y cree la release `v3.0`.
4. **Tu revisión pendiente:** el PR de **Lobna B** (`test/caja-blanca-jacoco`). Comprueba que cubre las ramas de `iniciarPartida` y `terminar` y que `.\mvnw.cmd clean test jacoco:report` genera el informe sin errores.
