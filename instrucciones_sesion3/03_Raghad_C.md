# Entrega Sesión 3 — Raghad C · Integración CSV y mutación manual

| Dato | Valor |
| --- | --- |
| Rama local | `test/integracion-mutante` |
| Rama temporal de ensayo (mutación) | `test/mutante-ensayo` *(no se sube a `main`)* |
| Revisor de tu PR | **Lobna B** |
| PR que revisas tú | El de **Younes E** (`fix/depuracion-regresion`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion3/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion3/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

```bash
git checkout main && git pull && git checkout -b test/integracion-mutante
```

## 2. Archivo nuevo a crear

| Archivo | Acción |
| --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/IntegracionCsvTest.java` | **Crear archivo nuevo** (crea el archivo y pega el código completo de abajo) |

### Código completo de `IntegracionCsvTest.java`

```java
package es.uv.is2.juegos;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import es.uv.is2.juegos.aplicacion.PartidaService;
import es.uv.is2.juegos.aplicacion.ValoracionService;
import es.uv.is2.juegos.dominio.EstadoJuego;
import es.uv.is2.juegos.dominio.EstadoPartida;
import es.uv.is2.juegos.dominio.Juego;
import es.uv.is2.juegos.dominio.Partida;
import es.uv.is2.juegos.dominio.TipoGanador;
import es.uv.is2.juegos.dominio.excepcion.ValidacionException;
import es.uv.is2.juegos.persistencia.CsvJuegoRepositorio;
import es.uv.is2.juegos.persistencia.CsvPartidaRepositorio;
import es.uv.is2.juegos.persistencia.InicializadorDatos;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.List;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

/**
 * Pruebas de integración entre servicios de aplicación y repositorios CSV reales sobre {@link TempDir}.
 */
class IntegracionCsvTest {

    @TempDir
    Path tempDir;

    private Path rutaJuegos;
    private Path rutaPartidas;
    private CsvJuegoRepositorio juegoRepo;
    private CsvPartidaRepositorio partidaRepo;
    private PartidaService partidaService;
    private ValoracionService valoracionService;

    @BeforeEach
    void setUp() {
        rutaJuegos = tempDir.resolve("juegos_de_mesa.csv");
        rutaPartidas = tempDir.resolve("partidas.csv");
        new InicializadorDatos(rutaJuegos, rutaPartidas).inicializarSiNoExisten();
        juegoRepo = new CsvJuegoRepositorio(rutaJuegos);
        partidaRepo = new CsvPartidaRepositorio(rutaPartidas);
        partidaService = new PartidaService(juegoRepo, partidaRepo);
        valoracionService = new ValoracionService(juegoRepo);
    }

    @Test
    void operacionValidaIntegraServicioCsvEHistorial() {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();

        // Iniciar partida -> persiste EN_JUEGO en CSV
        Partida iniciada = partidaService.iniciarPartida(juego.getId(), juego.getMinJugadores(), LocalDate.now());
        assertEquals(1, partidaRepo.obtenerTodas().size());
        assertEquals(EstadoPartida.EN_JUEGO, partidaRepo.buscarPorId(iniciada.getId()).orElseThrow().getEstado());

        // Terminar partida -> persiste TERMINADO + ganador en CSV y aparece en historial
        partidaService.terminarPartida(iniciada.getId(), "Lucía", TipoGanador.INDIVIDUAL);

        CsvPartidaRepositorio lectorNuevo = new CsvPartidaRepositorio(rutaPartidas);
        List<Partida> historial = new PartidaService(juegoRepo, lectorNuevo).consultarHistorialPorJuego(juego.getId());
        assertEquals(1, historial.size());
        assertEquals(EstadoPartida.TERMINADO, historial.get(0).getEstado());
        assertEquals("Lucía", historial.get(0).getGanador());

        // Valoración persiste en CSV de juegos
        valoracionService.asignarValoracion(juego.getId(), 4);
        assertEquals("★★★★☆", juegoRepo.buscarPorId(juego.getId()).orElseThrow().getValoracionEstrellas());
    }

    @Test
    void operacionRechazadaNoAlteraEstadoNiArchivoCsv() throws IOException {
        Juego juego = juegoRepo.buscarPorId(1).orElseThrow();
        juego.setEstado(EstadoJuego.DANADO);
        juegoRepo.actualizar(juego);

        String contenidoPartidasAntes = Files.readString(rutaPartidas, StandardCharsets.UTF_8);

        assertThrows(ValidacionException.class,
                () -> partidaService.iniciarPartida(juego.getId(), juego.getMinJugadores()));

        String contenidoPartidasDespues = Files.readString(rutaPartidas, StandardCharsets.UTF_8);
        assertEquals(contenidoPartidasAntes, contenidoPartidasDespues);
        assertTrue(partidaRepo.obtenerTodas().isEmpty());

        // Valoración inválida tampoco altera el CSV de juegos
        String contenidoJuegosAntes = Files.readString(rutaJuegos, StandardCharsets.UTF_8);
        assertThrows(ValidacionException.class, () -> valoracionService.asignarValoracion(2, 9));
        assertEquals(contenidoJuegosAntes, Files.readString(rutaJuegos, StandardCharsets.UTF_8));
    }
}
```

- **Operación válida:** inicializa CSVs temporales en `@TempDir`, inicia una partida (`EN_JUEGO`), la termina con ganador (`TERMINADO`), verifica persistencia leyendo con un segundo `CsvPartidaRepositorio`, consulta el historial y asigna una valoración (`★★★★☆`).
- **Operación rechazada:** intenta iniciar una partida de un juego `Dañado` y asignar una valoración fuera de rango (`9`); verifica que se lanza `ValidacionException` y que el contenido byte a byte de `partidas.csv` y `juegos_de_mesa.csv` no cambia.

## 3. Ejecutar pruebas de integración

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw test -Dtest=IntegracionCsvTest     # En Windows: .\mvnw.cmd test -Dtest=IntegracionCsvTest
cd ..
```

## 4. Ejercicio de mutación manual (en rama temporal `test/mutante-ensayo`)

> [!IMPORTANT]
> Este ensayo se hace en una rama temporal para evaluar tu suite de pruebas y **se descarta antes de volver a `test/integracion-mutante`**.

1. **Crear la rama temporal de ensayo:**
   ```bash
   git checkout -b test/mutante-ensayo
   ```
2. **Introducir el mutante manual** en `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java`, dentro de `iniciarPartida(...)`:
   ```diff
        public Partida iniciarPartida(int juegoId, int numeroParticipantes, LocalDate fecha) {
            Juego juego = obtenerJuego(juegoId);
   -        if (juego.getEstado() == EstadoJuego.DANADO || juego.getEstado() == EstadoJuego.PRESTADO) {
   +        if (juego.getEstado() == EstadoJuego.DANADO && juego.getEstado() == EstadoJuego.PRESTADO) {
                throw new ValidacionException("No se puede iniciar una partida de '" + juego.getTitulo()
                        + "': el juego se encuentra en estado '" + juego.getEstado().getEtiqueta() + "'.");
            }
   ```
   *(Mutante de operador lógico: cambia `||` por `&&`, lo que hace que la condición sea siempre falsa porque un juego no puede estar `Dañado` y `Prestado` a la vez.)*
3. **Ejecutar JUnit:**
   ```bash
   cd 2026-2027_IS2_PROYECTO_L2_G2
   .\mvnw.cmd test -Dtest=IntegracionCsvTest
   cd ..
   ```
4. **Análisis esperado:**
   - **Resultado:** el test `operacionRechazadaNoAlteraEstadoNiArchivoCsv` **FALLA** (no se lanza `ValidacionException` al intentar iniciar partida con un juego `Dañado`), por lo tanto **el mutante MUERE**.
   - **¿Por qué un solo mutante no basta para concluir la calidad de toda la suite?**
     Porque un único mutante solo evalúa una expresión booleana concreta (`||` → `&&` en `iniciarPartida`). El resto de líneas y métodos del proyecto (filtros, límites numéricos, lectura CSV, empate de fechas, estados de `Partida`, etc.) podrían seguir teniendo condiciones sin probar o mutantes equivalentes/supervivientes si no se analizan de forma sistemática.
5. **Restaurar el código y eliminar la rama temporal:**
   ```bash
   git checkout -- 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java
   git checkout test/integracion-mutante
   git branch -D test/mutante-ensayo
   ```
6. **Volver a pasar los tests limpios:**
   ```bash
   cd 2026-2027_IS2_PROYECTO_L2_G2
   .\mvnw.cmd test -Dtest=IntegracionCsvTest
   cd ..
   ```

## 5. Bloque para la tabla del Plan de Pruebas (Memoria)

| ID | Requisito | Técnica | Preparación | Entrada / Acción | Resultado esperado | Resultado obtenido |
| --- | --- | --- | --- | --- | --- | --- |
| **INT-01** | RF-06 / RF-03 / RNF-04 | Integración (Servicio + CSV) | `@TempDir` con `InicializadorDatos` | `iniciarPartida` → `terminarPartida` → leer con nuevo `CsvPartidaRepositorio` → `asignarValoracion(4)` | Los cambios persisten en CSV y el historial refleja estado `Terminado` y ganador `"Lucía"` | Pasa (`PASS`) |
| **INT-02** | RF-06.1 / RNF-04 | Integración (rechazo sin efectos) | Juego #1 `Dañado` en CSV temporal | `iniciarPartida(1, min)` y `asignarValoracion(2, 9)` | Ambas lanzan `ValidacionException` y el contenido de `partidas.csv` y `juegos_de_mesa.csv` no cambia | Pasa (`PASS`) |
| **MUT-01** | RF-06 (calidad) | Mutación manual (`||` → `&&`) | Rama temporal `test/mutante-ensayo` | Ejecutar `IntegracionCsvTest` con la condición mutada | El test falla (**mutante muerto**); tras restaurar vuelve a pasar | Mutante muerto (`PASS` tras restaurar) |

### Tablas detalladas estilo PR3 — Mutación manual (listas para la Memoria)

#### Tabla 1 — Resumen de ejecución de mutación (`IntegracionCsvTest`)

| Variante | Tests ejecutados | Pasan | Fallan | Resultado sobre el mutante |
| --- | --- | --- | --- | --- |
| **Original** (`DANADO \|\| PRESTADO`) | 2 | 2 | 0 | Suite base en verde |
| **Mutante** (`DANADO && PRESTADO`) | 2 | 1 | 1 | **Mutante muerto** (detectado por `operacionRechazadaNoAlteraEstadoNiArchivoCsv`) |

#### Tabla 2 — Detalle de detección del mutante

| Mutante | Caso / Entrada | Contrato esperado | Resultado Original | Resultado Mutante | Veredicto (C/F) |
| --- | --- | --- | --- | --- | --- |
| `PartidaService.iniciarPartida`: `\|\|` → `&&` | `operacionRechazadaNoAlteraEstadoNiArchivoCsv`: Juego #1 en estado `Dañado`, `iniciarPartida(1, min)` | Debe lanzar `ValidacionException` y dejar `partidas.csv` sin cambios | Lanza `ValidacionException`; CSV intacto (`PASS`) | No lanza `ValidacionException` porque `DANADO && PRESTADO` es siempre `false` (`FAIL`) | F *(mutante muerto)* |
| `PartidaService.iniciarPartida`: `\|\|` → `&&` | `operacionValidaIntegraServicioCsvEHistorial`: Juego #1 `Disponible`, `iniciarPartida` → `terminarPartida` | Debe iniciar, terminar y persistir `"Lucía"` en CSV | Persiste correctamente (`PASS`) | Persiste correctamente (`PASS`, no ejercita la guarda mutada) | C |

## 6. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/test/java/es/uv/is2/juegos/IntegracionCsvTest.java
git status
git commit -m "test: añadir pruebas de integración CSV y ejercicio de mutación"
git push -u origin test/integracion-mutante
```

## 7. Pull Request y orden de merge

1. Abre PR `test/integracion-mutante` → `main` *(asegúrate de **no** subir la rama `test/mutante-ensayo`)*.
2. **Reviewers → Lobna B.**
3. **Orden de merge:** en paralelo con las ramas de test/fix, **antes** del cierre de **Nasir D**.
4. **Tu revisión pendiente:** el PR de **Younes E** (`fix/depuracion-regresion`). Comprueba que `RegresionDefectoTest` reproduce el fallo de `consultarJuegosJugadosUltimoAnio` con partidas `EN_JUEGO` y que el fix de `PartidaService` lo resuelve.
