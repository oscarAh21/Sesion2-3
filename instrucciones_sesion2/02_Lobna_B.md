# Entrega Sesión 2 — Lobna B · Unificación de búsqueda y limpieza de Catálogo

| Dato | Valor |
| --- | --- |
| Rama local | `feat/unificar-busqueda` |
| Tarea | Eliminar la búsqueda por nombre exacto, limpiar la pestaña Catálogo (sin botón ni mensajes residuales) y mantener únicamente el filtro por nombre parcial |
| Revisor de tu PR | **Raghad C** |
| PR que revisas tú | El de **Oscar A** (`feat/partidas-logica`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/unificar-busqueda
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/unificar-busqueda`

## 2. Resumen de archivos

| Archivo | Acción | Qué se cambia |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/CatalogoService.java` | Editar líneas | Quitar `buscarPorNombreExacto` y el import sin uso |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/JuegoRepositorio.java` | Editar líneas | Quitar `buscarPorTituloExacto` de la interfaz |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvJuegoRepositorio.java` | Editar líneas | Quitar la implementación de `buscarPorTituloExacto` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` | Editar líneas | Quitar panel de búsqueda, botón *Ver catálogo completo* y método `buscarPorNombreExacto` |

> [!TIP]
> `CatalogoPanel.java` también lo edita **Raghad C** (solo 1 línea en `mostrarDetalleSeleccionado`). No toques esa línea: así ambos PR se fusionan sin conflictos.

## 3. Cambios quirúrgicos paso a paso (línea a línea)

### 3.6. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/CatalogoService.java` — **Editar líneas concretas**

Elimina el import de `ValidacionException`, actualiza el Javadoc y borra el método `buscarPorNombreExacto`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -2,13 +2,12 @@ package es.uv.is2.juegos.aplicacion;
 
 import es.uv.is2.juegos.dominio.Juego;
 import es.uv.is2.juegos.dominio.excepcion.JuegoNoEncontradoException;
-import es.uv.is2.juegos.dominio.excepcion.ValidacionException;
 import es.uv.is2.juegos.dominio.repositorio.JuegoRepositorio;
 import java.util.List;
 import java.util.Objects;
 
 /**
- * Servicio de aplicación para RF-01: Catálogo de juegos y consulta por nombre exacto.
+ * Servicio de aplicación para RF-01: Catálogo de juegos.
  * Responsabilidad asignada al Integrante A.
  */
 public class CatalogoService {
@@ -33,15 +32,4 @@ public class CatalogoService {
         return juegoRepositorio.buscarPorId(juegoId)
                 .orElseThrow(() -> new JuegoNoEncontradoException(juegoId));
     }
-
-    /**
-     * Consulta los juegos cuyo título coincide exactamente con el nombre indicado
-     * (sin distinguir mayúsculas ni minúsculas).
-     */
-    public List<Juego> buscarPorNombreExacto(String nombre) {
-        if (nombre == null || nombre.isBlank()) {
-            throw new ValidacionException("Debe introducir un nombre exacto para realizar la búsqueda.");
-        }
-        return juegoRepositorio.buscarPorTituloExacto(nombre.trim());
-    }
 }

```

### 3.7. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/JuegoRepositorio.java` — **Editar líneas concretas**

Elimina la declaración de `buscarPorTituloExacto`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -19,11 +19,6 @@ public interface JuegoRepositorio {
      */
     Optional<Juego> buscarPorId(int id);
 
-    /**
-     * Busca todos los juegos cuyo título coincida exactamente (ignorando mayúsculas/minúsculas).
-     */
-    List<Juego> buscarPorTituloExacto(String titulo);
-
     /**
      * Actualiza un juego existente en el catálogo. No permite incorporar títulos nuevos.
      */

```

### 3.8. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvJuegoRepositorio.java` — **Editar líneas concretas**

Elimina la implementación de `buscarPorTituloExacto`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -71,17 +71,6 @@ public class CsvJuegoRepositorio implements JuegoRepositorio {
                 .findFirst();
     }
 
-    @Override
-    public List<Juego> buscarPorTituloExacto(String titulo) {
-        if (titulo == null || titulo.isBlank()) {
-            throw new ValidacionException("El nombre del juego a buscar no puede estar vacío.");
-        }
-        String buscado = titulo.trim();
-        return obtenerTodos().stream()
-                .filter(j -> j.getTitulo().equalsIgnoreCase(buscado))
-                .toList();
-    }
-
     @Override
     public void actualizar(Juego juegoActualizado) {
         if (juegoActualizado == null) {

```

### 3.9. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` — **Editar líneas concretas**

Elimina los imports, atributos, panel superior de búsqueda (incluidos *Buscar por nombre exacto* y *Ver catálogo completo*), listeners y método `buscarPorNombreExacto()` sin dejar mensajes residuales:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -6,21 +6,18 @@ import es.uv.is2.juegos.dominio.excepcion.DominioException;
 import es.uv.is2.juegos.dominio.excepcion.PersistenciaException;
 import es.uv.is2.juegos.presentacion.modelo.JuegoTableModel;
 import java.awt.BorderLayout;
-import java.awt.FlowLayout;
 import java.awt.GridLayout;
 import java.util.List;
 import javax.swing.BorderFactory;
-import javax.swing.JButton;
 import javax.swing.JLabel;
 import javax.swing.JOptionPane;
 import javax.swing.JPanel;
 import javax.swing.JScrollPane;
 import javax.swing.JTable;
-import javax.swing.JTextField;
 import javax.swing.ListSelectionModel;
 
 /**
- * Panel Swing para RF-01: Visualización del catálogo completo y consulta por nombre exacto.
+ * Panel Swing para RF-01: Visualización del catálogo de juegos.
  * Responsabilidad asignada al Integrante A.
  */
 public class CatalogoPanel extends JPanel {
@@ -28,7 +25,6 @@ public class CatalogoPanel extends JPanel {
     private final transient CatalogoService catalogoService;
     private final JuegoTableModel tableModel;
     private final JTable tablaJuegos;
-    private final JTextField txtNombreExacto;
     private final JLabel lblResumen;
     private final JLabel lblDetalle;
 
@@ -36,7 +32,6 @@ public class CatalogoPanel extends JPanel {
         this.catalogoService = catalogoService;
         this.tableModel = new JuegoTableModel();
         this.tablaJuegos = new JTable(tableModel);
-        this.txtNombreExacto = new JTextField(25);
         this.lblResumen = new JLabel(" ");
         this.lblDetalle = new JLabel("Seleccione un juego de la tabla para ver su información detallada.");
 
@@ -47,16 +42,6 @@ public class CatalogoPanel extends JPanel {
         setLayout(new BorderLayout(10, 10));
         setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
 
-        JPanel panelBusqueda = new JPanel(new FlowLayout(FlowLayout.LEFT, 8, 5));
-        panelBusqueda.setBorder(BorderFactory.createTitledBorder("Consulta por nombre exacto (RF-01)"));
-        JButton btnBuscar = new JButton("Buscar por nombre exacto");
-        JButton btnVerTodos = new JButton("Ver catálogo completo");
-
-        panelBusqueda.add(new JLabel("Nombre exacto:"));
-        panelBusqueda.add(txtNombreExacto);
-        panelBusqueda.add(btnBuscar);
-        panelBusqueda.add(btnVerTodos);
-
         tablaJuegos.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
         tablaJuegos.setAutoCreateRowSorter(true);
         JScrollPane scrollPane = new JScrollPane(tablaJuegos);
@@ -66,14 +51,9 @@ public class CatalogoPanel extends JPanel {
         panelInferior.add(lblDetalle);
         panelInferior.add(lblResumen);
 
-        add(panelBusqueda, BorderLayout.NORTH);
         add(scrollPane, BorderLayout.CENTER);
         add(panelInferior, BorderLayout.SOUTH);
 
-        btnBuscar.addActionListener(e -> buscarPorNombreExacto());
-        btnVerTodos.addActionListener(e -> recargar());
-        txtNombreExacto.addActionListener(e -> buscarPorNombreExacto());
-
         tablaJuegos.getSelectionModel().addListSelectionListener(e -> {
             if (!e.getValueIsAdjusting()) {
                 mostrarDetalleSeleccionado();
@@ -92,22 +72,6 @@ public class CatalogoPanel extends JPanel {
         }
     }
 
-    private void buscarPorNombreExacto() {
-        try {
-            List<Juego> encontrados = catalogoService.buscarPorNombreExacto(txtNombreExacto.getText());
-            tableModel.setJuegos(encontrados);
-            lblResumen.setText("Resultados exactos encontrados: " + encontrados.size());
-            if (encontrados.isEmpty()) {
-                JOptionPane.showMessageDialog(this,
-                        "No se encontró ningún juego con el nombre exacto '" + txtNombreExacto.getText().trim() + "'.",
-                        "Sin resultados",
-                        JOptionPane.INFORMATION_MESSAGE);
-            }
-        } catch (DominioException | PersistenciaException ex) {
-            mostrarError(ex.getMessage());
-        }
-    }
-
     private void mostrarDetalleSeleccionado() {
         int filaVista = tablaJuegos.getSelectedRow();
         if (filaVista < 0) {

```

## 4. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

Prueba manual: `./mvnw exec:java` → pestaña **Catálogo**: solo se ve la tabla y el panel inferior de detalle (sin búsqueda exacta, sin botón *Ver catálogo completo* y sin avisos). En **Filtros → Nombre**, la búsqueda por coincidencia parcial sigue funcionando igual.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/CatalogoService.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/repositorio/JuegoRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/persistencia/CsvJuegoRepositorio.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java
git status
git commit -m "feat(busqueda): eliminar búsqueda exacta y limpiar pestaña Catálogo"
git push -u origin feat/unificar-busqueda
```

Comprueba en el segundo `git status` que **solo** aparecen tus archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/unificar-busqueda`.
2. Título: `feat: unificar búsqueda por nombre y limpiar pestaña Catálogo`.
3. **Reviewers → Raghad C.**
4. Tu revisión pendiente: el PR de **Oscar A** (`feat/partidas-logica`). Comprueba que existen `EstadoPartida`, la restricción por juego (no global), la restricción por estado del juego (`Dañado` / `Prestado`), el ID automático y la persistencia compatible en `CsvPartidaRepositorio`.