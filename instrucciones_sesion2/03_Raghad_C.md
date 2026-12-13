# Entrega Sesión 2 — Raghad C · Lógica y persistencia de partidas con estado

| Dato | Valor |
| --- | --- |
| Rama local | `feat/partidas-logica` |
| Tarea | Añadir `EstadoPartida` (`EN_JUEGO` / `TERMINADO`), ganador solo al terminar, restricción por juego y por estado del juego (`Dañado` / `Prestado`), ID automático y persistencia compatible en `CsvPartidaRepositorio` |
| Revisor de tu PR | **Lobna B** |
| PR que revisas tú | El de **Nasir D** (`docs/acuerdos-y-adr-v2`) |

> [!IMPORTANT]
> **Orden de merge:** **Tú (Raghad C) debes hacer merge a `main` ANTES que Younes E (`feat/partidas-consola`).** Su interfaz usa `EstadoPartida` y llama directamente a `iniciarPartida`, `terminarPartida`, `consultarEstadoPartida` y `listarPartidasEnJuego`. Avisa a Younes en cuanto tu PR esté en `main`.

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/partidas-logica
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/partidas-logica`

## 2. Resumen de archivos

| Archivo | Acción | Qué se cambia |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java` | **Crear archivo nuevo** | Enum `EN_JUEGO` / `TERMINADO` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java` | Editar líneas | Añadir `estado`, constructor de 7 params, validación de ganador y `terminar(...)` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/PartidaRepositorio.java` | Editar líneas | Añadir `buscarPorId(int)` y `actualizar(Partida)` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvPartidaRepositorio.java` | Editar líneas | Soportar 7 cols (legado) / 8 cols con `Estado`, `buscarPorId` y `actualizar` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` | Editar líneas | Reemplazar registro directo por `iniciarPartida` (reglas de estado y por juego, ID auto), `terminarPartida`, `consultarEstadoPartida`, `obtenerPartidaEnJuego` y `listarPartidasEnJuego` |

*(`Main.java` no necesita ningún cambio.)*

## 3. Cambios quirúrgicos paso a paso (línea a línea)

### 3.10. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java` — **Editar líneas concretas**

Sustituye `registrarPartida*` por `iniciarPartida` (valida que el juego no esté `Dañado` ni `Prestado`, ni tenga otra partida `EN_JUEGO` del mismo juego; ID automático), `terminarPartida*`, `consultarEstadoPartida`, `obtenerPartidaEnJuego` y `listarPartidasEnJuego`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -1,5 +1,7 @@
 package es.uv.is2.juegos.aplicacion;
 
+import es.uv.is2.juegos.dominio.EstadoJuego;
+import es.uv.is2.juegos.dominio.EstadoPartida;
 import es.uv.is2.juegos.dominio.Juego;
 import es.uv.is2.juegos.dominio.Partida;
 import es.uv.is2.juegos.dominio.TipoGanador;
@@ -12,11 +14,15 @@ import java.util.Comparator;
 import java.util.LinkedHashSet;
 import java.util.List;
 import java.util.Objects;
+import java.util.Optional;
 import java.util.Set;
 
 /**
- * Servicio de aplicación para RF-05: Registro de partidas, historial y juegos jugados en el último año.
- * Responsabilidad asignada al Integrante E.
+ * Servicio de aplicación para RF-05: Gestión unificada de partidas, estados (EN_JUEGO / TERMINADO),
+ * historial y juegos jugados en el último año.
+ * El identificador de cada partida se genera automáticamente.
+ * Solo se impide iniciar una partida si ya existe otra EN_JUEGO del mismo juego.
+ * El ganador se registra únicamente al terminar la partida.
  */
 public class PartidaService {
 
@@ -29,26 +35,79 @@ public class PartidaService {
     }
 
     /**
-     * Registra una partida con ganador (individual o equipo) o sin ganador si ganador y tipoGanador son nulos.
-     * Valida que el número de participantes se encuentre dentro del rango real del juego seleccionado.
+     * Inicia una nueva partida en estado {@link EstadoPartida#EN_JUEGO} con la fecha actual.
+     * No admite ganador al iniciar y genera el ID automáticamente.
      */
-    public Partida registrarPartida(int juegoId,
-                                    int numeroParticipantes,
-                                    String ganador,
-                                    TipoGanador tipoGanador,
-                                    LocalDate fecha) {
+    public Partida iniciarPartida(int juegoId, int numeroParticipantes) {
+        return iniciarPartida(juegoId, numeroParticipantes, LocalDate.now());
+    }
+
+    /**
+     * Inicia una nueva partida en estado {@link EstadoPartida#EN_JUEGO} para el juego y fecha indicados.
+     * Regla de negocio: no se puede iniciar una segunda partida EN_JUEGO del mismo juego,
+     * pero sí pueden coexistir partidas EN_JUEGO de juegos distintos.
+     */
+    public Partida iniciarPartida(int juegoId, int numeroParticipantes, LocalDate fecha) {
         Juego juego = obtenerJuego(juegoId);
+        if (juego.getEstado() == EstadoJuego.DANADO || juego.getEstado() == EstadoJuego.PRESTADO) {
+            throw new ValidacionException("No se puede iniciar una partida de '" + juego.getTitulo()
+                    + "': el juego se encuentra en estado '" + juego.getEstado().getEtiqueta() + "'.");
+        }
+        Optional<Partida> enJuegoMismoJuego = obtenerPartidaEnJuego(juegoId);
+        if (enJuegoMismoJuego.isPresent()) {
+            throw new ValidacionException("No se puede iniciar una nueva partida de '" + juego.getTitulo()
+                    + "': ya tiene una partida en juego (#" + enJuegoMismoJuego.get().getId()
+                    + "). Termínela antes de iniciar otra del mismo juego.");
+        }
         juego.validarNumeroParticipantes(numeroParticipantes);
         int nuevoId = partidaRepositorio.obtenerSiguienteId();
-        Partida partida = new Partida(nuevoId, juegoId, numeroParticipantes, ganador, tipoGanador, fecha);
+        Partida partida = new Partida(nuevoId, juegoId, numeroParticipantes, null, null,
+                fecha, EstadoPartida.EN_JUEGO);
         return partidaRepositorio.guardar(partida);
     }
 
     /**
-     * Registra expresamente una partida sin ganador.
+     * Termina una partida en juego sin ganador y persiste el cambio.
+     */
+    public Partida terminarPartidaSinGanador(int partidaId) {
+        return terminarPartida(partidaId, null, null);
+    }
+
+    /**
+     * Termina una partida en juego registrando su ganador (individual, equipo o sin ganador)
+     * y persiste el cambio.
+     */
+    public Partida terminarPartida(int partidaId, String ganador, TipoGanador tipoGanador) {
+        Partida partida = obtenerPartida(partidaId);
+        partida.terminar(ganador, tipoGanador);
+        partidaRepositorio.actualizar(partida);
+        return partida;
+    }
+
+    /**
+     * Consulta el estado actual (EN_JUEGO o TERMINADO) de una partida.
      */
-    public Partida registrarPartidaSinGanador(int juegoId, int numeroParticipantes, LocalDate fecha) {
-        return registrarPartida(juegoId, numeroParticipantes, null, null, fecha);
+    public EstadoPartida consultarEstadoPartida(int partidaId) {
+        return obtenerPartida(partidaId).getEstado();
+    }
+
+    /**
+     * Devuelve la partida en curso de un juego concreto, si existe.
+     */
+    public Optional<Partida> obtenerPartidaEnJuego(int juegoId) {
+        return partidaRepositorio.buscarPorJuegoId(juegoId).stream()
+                .filter(Partida::estaEnJuego)
+                .findFirst();
+    }
+
+    /**
+     * Devuelve todas las partidas que se encuentran actualmente en estado EN_JUEGO.
+     */
+    public List<Partida> listarPartidasEnJuego() {
+        return partidaRepositorio.obtenerTodas().stream()
+                .filter(Partida::estaEnJuego)
+                .sorted(Comparator.comparingInt(Partida::getId).reversed())
+                .toList();
     }
 
     /**
@@ -103,6 +162,12 @@ public class PartidaService {
                 .orElseThrow(() -> new JuegoNoEncontradoException(juegoId));
     }
 
+    private Partida obtenerPartida(int partidaId) {
+        return partidaRepositorio.buscarPorId(partidaId)
+                .orElseThrow(() -> new ValidacionException(
+                        "No existe ninguna partida con el identificador " + partidaId + "."));
+    }
+
     private void verificarJuegoExiste(int juegoId) {
         obtenerJuego(juegoId);
     }

```

### 3.11. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java` — **Crear archivo nuevo**

Sigue exactamente el mismo patrón que `EstadoJuego`:

Crea el archivo en esa ruta exacta y pega este contenido completo:

```java
package es.uv.is2.juegos.dominio;

import es.uv.is2.juegos.dominio.excepcion.ValidacionException;

/**
 * Estados posibles de una partida (v2).
 * Una partida se inicia en {@link #EN_JUEGO} y pasa a {@link #TERMINADO} al finalizar.
 */
public enum EstadoPartida {
    EN_JUEGO("En juego"),
    TERMINADO("Terminado");

    private final String etiqueta;

    EstadoPartida(String etiqueta) {
        this.etiqueta = etiqueta;
    }

    public String getEtiqueta() {
        return etiqueta;
    }

    /**
     * Convierte un texto (etiqueta o nombre del enum) en un {@link EstadoPartida}.
     */
    public static EstadoPartida fromTexto(String texto) {
        if (texto == null || texto.isBlank()) {
            throw new ValidacionException("El estado de la partida es obligatorio.");
        }
        String normalizado = texto.trim();
        for (EstadoPartida estado : values()) {
            if (estado.name().equalsIgnoreCase(normalizado)
                    || estado.etiqueta.equalsIgnoreCase(normalizado)) {
                return estado;
            }
        }
        throw new ValidacionException("Estado de partida no válido: '" + texto
                + "'. Valores permitidos: En juego, Terminado.");
    }

    @Override
    public String toString() {
        return etiqueta;
    }
}
```

### 3.12. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java` — **Editar líneas concretas**

Haz no-finales `ganador` y `tipoGanador`, añade `estado`, conserva el constructor de 6 params (asigna `TERMINADO`), extrae `validarCoherenciaGanador` y añade `terminar(...)`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -5,23 +5,43 @@ import java.time.LocalDate;
 import java.util.Objects;
 
 /**
- * Entidad de dominio que representa una partida jugada de un juego de mesa.
+ * Entidad de dominio que representa una partida de un juego de mesa.
+ * Cada partida tiene un estado ({@link EstadoPartida#EN_JUEGO} o {@link EstadoPartida#TERMINADO}).
+ * El ganador (individual, por equipo o sin ganador) solo se registra al terminar la partida.
  */
 public class Partida {
 
     private final int id;
     private final int juegoId;
     private final int numeroParticipantes;
-    private final String ganador;
-    private final TipoGanador tipoGanador;
+    private String ganador;
+    private TipoGanador tipoGanador;
     private final LocalDate fecha;
+    private EstadoPartida estado;
 
+    /**
+     * Crea una partida ya terminada (compatible con el registro histórico).
+     */
     public Partida(int id,
                    int juegoId,
                    int numeroParticipantes,
                    String ganador,
                    TipoGanador tipoGanador,
                    LocalDate fecha) {
+        this(id, juegoId, numeroParticipantes, ganador, tipoGanador, fecha, EstadoPartida.TERMINADO);
+    }
+
+    /**
+     * Crea una partida indicando expresamente su estado.
+     * Una partida {@link EstadoPartida#EN_JUEGO} todavía no puede tener ganador.
+     */
+    public Partida(int id,
+                   int juegoId,
+                   int numeroParticipantes,
+                   String ganador,
+                   TipoGanador tipoGanador,
+                   LocalDate fecha,
+                   EstadoPartida estado) {
         if (id <= 0) {
             throw new ValidacionException("El identificador de la partida debe ser un entero positivo.");
         }
@@ -37,13 +57,13 @@ public class Partida {
         if (fecha.isAfter(LocalDate.now())) {
             throw new ValidacionException("La fecha de la partida no puede ser posterior a la fecha actual.");
         }
-
-        boolean sinGanador = (ganador == null || ganador.isBlank());
-        if (sinGanador && tipoGanador != null) {
-            throw new ValidacionException("No se puede indicar tipo de ganador si la partida no tiene ganador.");
+        if (estado == null) {
+            throw new ValidacionException("El estado de la partida es obligatorio.");
         }
-        if (!sinGanador && tipoGanador == null) {
-            throw new ValidacionException("Cuando se indica un ganador es obligatorio especificar si es Individual o Equipo.");
+
+        boolean sinGanador = validarCoherenciaGanador(ganador, tipoGanador);
+        if (estado == EstadoPartida.EN_JUEGO && !sinGanador) {
+            throw new ValidacionException("Una partida en juego todavía no puede tener ganador.");
         }
 
         this.id = id;
@@ -52,6 +72,18 @@ public class Partida {
         this.ganador = sinGanador ? null : ganador.trim();
         this.tipoGanador = sinGanador ? null : tipoGanador;
         this.fecha = fecha;
+        this.estado = estado;
+    }
+
+    private static boolean validarCoherenciaGanador(String ganador, TipoGanador tipoGanador) {
+        boolean sinGanador = (ganador == null || ganador.isBlank());
+        if (sinGanador && tipoGanador != null) {
+            throw new ValidacionException("No se puede indicar tipo de ganador si la partida no tiene ganador.");
+        }
+        if (!sinGanador && tipoGanador == null) {
+            throw new ValidacionException("Cuando se indica un ganador es obligatorio especificar si es Individual o Equipo.");
+        }
+        return sinGanador;
     }
 
     public int getId() {
@@ -82,6 +114,35 @@ public class Partida {
         return fecha;
     }
 
+    public EstadoPartida getEstado() {
+        return estado;
+    }
+
+    public boolean estaEnJuego() {
+        return estado == EstadoPartida.EN_JUEGO;
+    }
+
+    /**
+     * Termina la partida sin ganador, pasando de {@link EstadoPartida#EN_JUEGO} a {@link EstadoPartida#TERMINADO}.
+     */
+    public void terminar() {
+        terminar(null, null);
+    }
+
+    /**
+     * Termina la partida registrando el resultado (ganador individual, equipo o sin ganador).
+     * Solo se permite la transición {@link EstadoPartida#EN_JUEGO} → {@link EstadoPartida#TERMINADO}.
+     */
+    public void terminar(String ganador, TipoGanador tipoGanador) {
+        if (estado == EstadoPartida.TERMINADO) {
+            throw new ValidacionException("La partida #" + id + " ya está terminada.");
+        }
+        boolean sinGanador = validarCoherenciaGanador(ganador, tipoGanador);
+        this.ganador = sinGanador ? null : ganador.trim();
+        this.tipoGanador = sinGanador ? null : tipoGanador;
+        this.estado = EstadoPartida.TERMINADO;
+    }
+
     @Override
     public boolean equals(Object o) {
         if (this == o) {
@@ -100,6 +161,6 @@ public class Partida {
 
     @Override
     public String toString() {
-        return "Partida #" + id + " (Juego #" + juegoId + ", " + fecha + ")";
+        return "Partida #" + id + " (Juego #" + juegoId + ", " + fecha + ", " + estado.getEtiqueta() + ")";
     }
 }

```

### 3.13. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/PartidaRepositorio.java` — **Editar líneas concretas**

Añade `buscarPorId` y `actualizar`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -2,9 +2,10 @@ package es.uv.is2.juegos.dominio.repositorio;
 
 import es.uv.is2.juegos.dominio.Partida;
 import java.util.List;
+import java.util.Optional;
 
 /**
- * Contrato de persistencia para el historial de partidas.
+ * Contrato de persistencia para las partidas.
  */
 public interface PartidaRepositorio {
 
@@ -13,6 +14,11 @@ public interface PartidaRepositorio {
      */
     List<Partida> obtenerTodas();
 
+    /**
+     * Busca una partida por su identificador único.
+     */
+    Optional<Partida> buscarPorId(int id);
+
     /**
      * Devuelve las partidas asociadas a un juego concreto.
      */
@@ -24,7 +30,12 @@ public interface PartidaRepositorio {
     Partida guardar(Partida partida);
 
     /**
-     * Calcula el siguiente identificador disponible para una nueva partida.
+     * Actualiza una partida existente (por ejemplo, al cambiar su estado y registrar el ganador).
+     */
+    void actualizar(Partida partida);
+
+    /**
+     * Calcula el siguiente identificador único disponible para una nueva partida.
      */
     int obtenerSiguienteId();
 }

```

### 3.14. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvPartidaRepositorio.java` — **Editar líneas concretas**

Añade la columna `Estado` (8 columnas) manteniendo lectura compatible de filas antiguas de 7 columnas (tratadas como `TERMINADO`):

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -1,5 +1,6 @@
 package es.uv.is2.juegos.persistencia;
 
+import es.uv.is2.juegos.dominio.EstadoPartida;
 import es.uv.is2.juegos.dominio.Partida;
 import es.uv.is2.juegos.dominio.TipoGanador;
 import es.uv.is2.juegos.dominio.excepcion.PersistenciaException;
@@ -14,15 +15,19 @@ import java.time.format.DateTimeParseException;
 import java.util.ArrayList;
 import java.util.HashSet;
 import java.util.List;
+import java.util.Optional;
 import java.util.Set;
 
 /**
  * Implementación del repositorio de partidas basada en archivo CSV.
+ * Admite lectura compatible de filas de 7 columnas (sin columna Estado, tratadas como TERMINADO)
+ * y escribe siempre 8 columnas incluyendo el estado actual.
  */
 public class CsvPartidaRepositorio implements PartidaRepositorio {
 
-    public static final String CABECERA = "\"ID\";\"JuegoID\";\"Participantes\";\"TieneGanador\";\"Ganador\";\"TipoGanador\";\"Fecha\"";
-    private static final int NUM_COLUMNAS = 7;
+    public static final String CABECERA = "\"ID\";\"JuegoID\";\"Participantes\";\"TieneGanador\";\"Ganador\";\"TipoGanador\";\"Fecha\";\"Estado\"";
+    private static final int NUM_COLUMNAS_LEGADO = 7;
+    private static final int NUM_COLUMNAS = 8;
 
     private final Path rutaArchivo;
 
@@ -64,6 +69,13 @@ public class CsvPartidaRepositorio implements PartidaRepositorio {
         }
     }
 
+    @Override
+    public Optional<Partida> buscarPorId(int id) {
+        return obtenerTodas().stream()
+                .filter(p -> p.getId() == id)
+                .findFirst();
+    }
+
     @Override
     public List<Partida> buscarPorJuegoId(int juegoId) {
         return obtenerTodas().stream()
@@ -86,6 +98,26 @@ public class CsvPartidaRepositorio implements PartidaRepositorio {
         return partida;
     }
 
+    @Override
+    public void actualizar(Partida partidaActualizada) {
+        if (partidaActualizada == null) {
+            throw new ValidacionException("La partida a actualizar no puede ser nula.");
+        }
+        List<Partida> todas = new ArrayList<>(obtenerTodas());
+        boolean encontrado = false;
+        for (int i = 0; i < todas.size(); i++) {
+            if (todas.get(i).getId() == partidaActualizada.getId()) {
+                todas.set(i, partidaActualizada);
+                encontrado = true;
+                break;
+            }
+        }
+        if (!encontrado) {
+            throw new ValidacionException("No existe ninguna partida con el identificador " + partidaActualizada.getId() + ".");
+        }
+        guardarTodas(todas);
+    }
+
     @Override
     public int obtenerSiguienteId() {
         return obtenerTodas().stream()
@@ -105,9 +137,10 @@ public class CsvPartidaRepositorio implements PartidaRepositorio {
 
     private Partida deserializarLinea(String linea, int numLinea) {
         List<String> cols = CsvUtil.parsearLinea(linea);
-        if (cols.size() != NUM_COLUMNAS) {
+        if (cols.size() != NUM_COLUMNAS && cols.size() != NUM_COLUMNAS_LEGADO) {
             throw new ValidacionException("Formato CSV inválido en partidas (línea " + numLinea
-                    + "): se esperaban " + NUM_COLUMNAS + " columnas y se encontraron " + cols.size() + ".");
+                    + "): se esperaban " + NUM_COLUMNAS_LEGADO + " o " + NUM_COLUMNAS
+                    + " columnas y se encontraron " + cols.size() + ".");
         }
         int id = CsvUtil.parsearEntero(cols.get(0), "ID partida (línea " + numLinea + ")");
         int juegoId = CsvUtil.parsearEntero(cols.get(1), "JuegoID (línea " + numLinea + ")");
@@ -116,6 +149,9 @@ public class CsvPartidaRepositorio implements PartidaRepositorio {
         String ganadorTexto = cols.get(4);
         String tipoTexto = cols.get(5);
         LocalDate fecha = parsearFecha(cols.get(6), numLinea);
+        EstadoPartida estado = cols.size() == NUM_COLUMNAS
+                ? EstadoPartida.fromTexto(cols.get(7))
+                : EstadoPartida.TERMINADO;
 
         boolean tieneGanador;
         if ("SI".equalsIgnoreCase(tieneGanadorTexto) || "TRUE".equalsIgnoreCase(tieneGanadorTexto)) {
@@ -127,13 +163,13 @@ public class CsvPartidaRepositorio implements PartidaRepositorio {
         }
 
         if (!tieneGanador) {
-            return new Partida(id, juegoId, participantes, null, null, fecha);
+            return new Partida(id, juegoId, participantes, null, null, fecha, estado);
         }
         if (ganadorTexto.isBlank()) {
             throw new ValidacionException("La partida en línea " + numLinea + " indica que tiene ganador pero el campo Ganador está vacío.");
         }
         TipoGanador tipo = TipoGanador.fromTexto(tipoTexto);
-        return new Partida(id, juegoId, participantes, ganadorTexto, tipo, fecha);
+        return new Partida(id, juegoId, participantes, ganadorTexto, tipo, fecha, estado);
     }
 
     private LocalDate parsearFecha(String texto, int numLinea) {
@@ -157,6 +193,7 @@ public class CsvPartidaRepositorio implements PartidaRepositorio {
                 + ";" + tieneGanador
                 + ";" + ganador
                 + ";" + tipo
-                + ";" + p.getFecha();
+                + ";" + p.getFecha()
+                + ";" + CsvUtil.formatearTexto(p.getEstado().getEtiqueta());
     }
 }

```

## 4. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/EstadoPartida.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Partida.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/PartidaRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvPartidaRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java
git status
git commit -m "feat(partidas): añadir estados EN_JUEGO/TERMINADO, reglas y persistencia"
git push -u origin feat/partidas-logica
```

Comprueba en el segundo `git status` que **solo** aparecen tus archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/partidas-logica`.
2. Título: `feat: lógica y persistencia de partidas con estado`.
3. **Reviewers → Lobna B.**
4. Cuando sea aprobado, haz merge a `main` y **avisa a Younes E** para que ejecute `git pull origin main` en su rama.
5. Tu revisión pendiente: el PR de **Nasir D** (`docs/acuerdos-y-adr-v2`). Comprueba que `requisitos.md` incluye A-19..A-21 y las reglas 14-16, y que `ADR-001-partidas-con-estado.md` coincide con tu implementación.