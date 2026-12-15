# Entrega Sesión 3 — Nasir D · Calidad con SonarQube, Refactorización, README y Release `v3.0`

| Dato | Valor |
| --- | --- |
| Rama local | `refactor/sonarqube-calidad` |
| Revisor de tu PR | **Younes E** |
| PR que revisas tú | El de **Oscar A** (`test/caja-negra-estados`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion3/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion3/"` y **nunca** uses `git add .` sin revisar `git status`.

> [!IMPORTANT]
> **Orden de ejecución:** espera a que los PRs de **Oscar A**, **Lobna B**, **Raghad C** y **Younes E** estén fusionados en `main` antes de crear tu rama desde `main` actualizado y lanzar SonarQube. El archivo `pom.xml` ya incluye `sonar-maven-plugin:5.0.0.4389` y `jacoco-maven-plugin:0.8.12`.

---

## 1. Crear la rama desde `main` actualizado (con todos los tests y el fix ya integrados)

```bash
git checkout main && git pull && git checkout -b refactor/sonarqube-calidad
```

## 2. Guía completa de SonarQube (antes de refactorizar)

1. **Arranca SonarQube en local** (Docker o binario local en `http://localhost:9000`) y genera un **Project Token** para `es.uv.is2:gestion-juegos-mesa`.
2. **Lanza el análisis inicial (referencia ANTES de refactorizar):**
   ```powershell
   cd 2026-2027_IS2_PROYECTO_L2_G2
   .\mvnw.cmd clean verify sonar:sonar -Dsonar.projectKey=es.uv.is2:gestion-juegos-mesa -Dsonar.host.url=http://localhost:9000 -Dsonar.token=TU_TOKEN_AQUI
   ```
   *(En Linux/macOS sustituye `.\mvnw.cmd` por `./mvnw`.)*
3. **Qué revisar en el panel (`http://localhost:9000/dashboard?id=es.uv.is2:gestion-juegos-mesa`):**
   - **Bugs** y **Vulnerabilities** (Reliability / Security).
   - **Code Smells** (Maintainability): métodos duplicados, wrappers triviales, bloques `try/catch` repetidos.
   - **Duplications (%):** bloques duplicados entre métodos.
   - **Coverage (%):** cobertura importada automáticamente desde `target/site/jacoco/jacoco.xml`.
4. **Capturas y métricas a guardar ANTES de refactorizar (para la memoria):**
   - Captura de la vista general (*Overview / Quality Gate*).
   - Captura de la pestaña *Issues → Code Smells* y *Measures → Duplications* + *Coverage*.
   - Anota los totales exactos: `Bugs`, `Vulnerabilities`, `Code Smells`, `% Duplicated Lines` y `% Coverage`.

---

## 3. Refactorizaciones quirúrgicas concretas (sin romper ningún test)

### 3.1. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java`
**Problema detectado:** comparador `Comparator.comparing(Partida::getFecha).thenComparingInt(Partida::getId).reversed()` duplicado en `consultarHistorialPorJuego` y `listarTodasLasPartidas`, además del método privado trivial `verificarJuegoExiste` que solo delega en `obtenerJuego`.

```diff
 public class PartidaService {
 
+    private static final Comparator<Partida> ORDEN_RECIENTE =
+            Comparator.comparing(Partida::getFecha).thenComparingInt(Partida::getId).reversed();
+
     private final JuegoRepositorio juegoRepositorio;
     private final PartidaRepositorio partidaRepositorio;
```

Y en los métodos de consulta y helpers al final de la clase:

```diff
     public List<Partida> consultarHistorialPorJuego(int juegoId) {
-        verificarJuegoExiste(juegoId);
+        obtenerJuego(juegoId);
         return partidaRepositorio.buscarPorJuegoId(juegoId).stream()
-                .sorted(Comparator.comparing(Partida::getFecha).thenComparingInt(Partida::getId).reversed())
+                .sorted(ORDEN_RECIENTE)
                 .toList();
     }
 
     /**
      * Devuelve todas las partidas registradas ordenadas de más reciente a más antigua.
      */
     public List<Partida> listarTodasLasPartidas() {
         return partidaRepositorio.obtenerTodas().stream()
-                .sorted(Comparator.comparing(Partida::getFecha).thenComparingInt(Partida::getId).reversed())
+                .sorted(ORDEN_RECIENTE)
                 .toList();
     }
```

```diff
     private Partida obtenerPartida(int partidaId) {
         return partidaRepositorio.buscarPorId(partidaId)
                 .orElseThrow(() -> new ValidacionException(
                         "No existe ninguna partida con el identificador " + partidaId + "."));
     }
-
-    private void verificarJuegoExiste(int juegoId) {
-        obtenerJuego(juegoId);
-    }
 }
```

### 3.2. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/EstadoJuegoService.java`
**Problema detectado:** búsqueda + lanzamiento de `JuegoNoEncontradoException` duplicados en `consultarEstado` y `cambiarEstado`.

```diff
     public EstadoJuego consultarEstado(int juegoId) {
-        Juego juego = juegoRepositorio.buscarPorId(juegoId)
-                .orElseThrow(() -> new JuegoNoEncontradoException(juegoId));
-        return juego.getEstado();
+        return obtenerJuego(juegoId).getEstado();
     }
 
     /**
      * Cambia el estado de un juego a cualquiera de los cinco estados permitidos y persiste el cambio.
      */
     public Juego cambiarEstado(int juegoId, EstadoJuego nuevoEstado) {
         if (nuevoEstado == null) {
             throw new ValidacionException("Debe seleccionar un estado válido.");
         }
-        Juego juego = juegoRepositorio.buscarPorId(juegoId)
-                .orElseThrow(() -> new JuegoNoEncontradoException(juegoId));
+        Juego juego = obtenerJuego(juegoId);
         juego.setEstado(nuevoEstado);
         juegoRepositorio.actualizar(juego);
         return juego;
     }
+
+    private Juego obtenerJuego(int juegoId) {
+        return juegoRepositorio.buscarPorId(juegoId)
+                .orElseThrow(() -> new JuegoNoEncontradoException(juegoId));
+    }
 }
```

### 3.3. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java`
**Problema detectado:** código duplicado entre `asignarValoracion()` y `modificarValoracion()` (comprobación de selección, lectura del combo, `try/catch` y notificación).

```diff
     private void asignarValoracion() {
-        Juego seleccionado = obtenerSeleccionado();
-        if (seleccionado == null) {
-            mostrarError("Seleccione primero un juego de la tabla.");
-            return;
-        }
-        Integer valor = (Integer) cmbValoracion.getSelectedItem();
-        try {
-            Juego actualizado = valoracionService.asignarValoracion(seleccionado.getId(), valor);
-            notificarExito("Valoración asignada: '" + actualizado.getTitulo() + "' tiene ahora " + Juego.formatearValoracionEstrellas(valor) + ".");
-        } catch (DominioException | PersistenciaException ex) {
-            mostrarError(ex.getMessage());
-        }
+        aplicarValoracion(true);
     }
 
     private void modificarValoracion() {
+        aplicarValoracion(false);
+    }
+
+    private void aplicarValoracion(boolean esNueva) {
         Juego seleccionado = obtenerSeleccionado();
         if (seleccionado == null) {
             mostrarError("Seleccione primero un juego de la tabla.");
             return;
         }
         Integer valor = (Integer) cmbValoracion.getSelectedItem();
         try {
-            Juego actualizado = valoracionService.modificarValoracion(seleccionado.getId(), valor);
-            notificarExito("Valoración modificada: '" + actualizado.getTitulo() + "' tiene ahora " + Juego.formatearValoracionEstrellas(valor) + ".");
+            Juego actualizado = esNueva
+                    ? valoracionService.asignarValoracion(seleccionado.getId(), valor)
+                    : valoracionService.modificarValoracion(seleccionado.getId(), valor);
+            String accion = esNueva ? "asignada" : "modificada";
+            notificarExito("Valoración " + accion + ": '" + actualizado.getTitulo()
+                    + "' tiene ahora " + Juego.formatearValoracionEstrellas(valor) + ".");
         } catch (DominioException | PersistenciaException ex) {
             mostrarError(ex.getMessage());
         }
     }
```

---

## 4. Actualizar `2026-2027_IS2_PROYECTO_L2_G2/README.md` (reproducible desde copia limpia)

Añade al final de `2026-2027_IS2_PROYECTO_L2_G2/README.md`:

```diff
 El fichero utiliza codificación UTF-8 y punto y coma (`;`) como separador.
+
+## Requisitos y ejecución desde una copia limpia
+
+- **Java:** JDK 21 (verificado con `java -version`).
+- **Construcción:** Maven Wrapper incluido (`./mvnw` en Linux/macOS, `.\mvnw.cmd` en Windows); no requiere instalar Maven globalmente.
+
+```powershell
+cd 2026-2027_IS2_PROYECTO_L2_G2
+
+# Compilar el proyecto
+.\mvnw.cmd clean compile
+
+# Ejecutar toda la batería de pruebas JUnit 5 y generar el informe JaCoCo
+.\mvnw.cmd clean test jacoco:report
+
+# Arrancar la aplicación de escritorio (Java Swing)
+.\mvnw.cmd exec:java
+```
+
+- El informe HTML de cobertura JaCoCo se genera en `target/site/jacoco/index.html`.
```

---

## 5. Verificación y comparativa DESPUÉS de refactorizar

1. Ejecuta todas las pruebas y el segundo análisis de SonarQube:
   ```powershell
   .\mvnw.cmd clean verify sonar:sonar -Dsonar.projectKey=es.uv.is2:gestion-juegos-mesa -Dsonar.host.url=http://localhost:9000 -Dsonar.token=TU_TOKEN_AQUI
   ```
2. Guarda las **capturas DESPUÉS de refactorizar** (mismos paneles: *Overview*, *Code Smells*, *Duplications*, *Coverage*) y anota la reducción en duplicidades y *code smells*.
3. Repite el guion de **pruebas de aceptación** de Younes E para confirmar que la aplicación sigue funcionando al 100%.

## 6. Subir cambios, PR y Release `v3.0`

1. **Subir la rama de refactorización:**
   ```bash
   git status
   git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/PartidaService.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/EstadoJuegoService.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java 2026-2027_IS2_PROYECTO_L2_G2/README.md
   git status
   git commit -m "refactor: eliminar duplicidades detectadas y documentar ejecución en README"
   git push -u origin refactor/sonarqube-calidad
   ```
2. **Pull Request:** abre PR `refactor/sonarqube-calidad` → `main`, asigna **Reviewers → Younes E**. (Y revisa tú el PR de **Oscar A**, `test/caja-negra-estados`.)
3. **Cierre final y Release `v3.0` (tras hacer merge de `refactor/sonarqube-calidad` a `main`):**
   ```bash
   git checkout main && git pull origin main
   cd 2026-2027_IS2_PROYECTO_L2_G2
   .\mvnw.cmd clean verify
   cd ..
   git tag -a v3.0 -m "Release v3.0 - Sesión 3 (Pruebas, Depuración, Calidad y SonarQube)"
   git push origin main --tags
   ```
