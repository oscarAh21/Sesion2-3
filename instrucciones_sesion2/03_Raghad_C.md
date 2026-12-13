# Entrega Sesión 2 — Raghad C · Valoración en estrellas (1 a 5)

| Dato | Valor |
| --- | --- |
| Rama local | `feat/valoracion-estrellas` |
| Tarea | Mostrar la valoración como estrellas enteras (`★★★☆☆`) manteniendo validación estricta 1-5 |
| Revisor de tu PR | **Lobna B** |
| PR que revisas tú | El de **Nasir D** (`docs/acuerdos-y-adr-v2`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/valoracion-estrellas
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/valoracion-estrellas`

## 2. Resumen de archivos

| Archivo | Acción | Qué se cambia |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/ValoracionService.java` | Editar líneas | Mostrar estrellas en el mensaje de valoración ya existente |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Juego.java` | Editar líneas | Añadir constantes y métodos `formatearValoracionEstrellas` / `getValoracionEstrellas` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` | Editar **1 línea** | Mostrar estrellas en el detalle inferior (sin pisar los cambios de Lobna B) |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java` | Editar líneas | Renderer con estrellas en el desplegable, etiqueta y mensajes de éxito |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/JuegoTableModel.java` | Editar **1 línea** | Mostrar estrellas en la columna *Valoración* |

> [!TIP]
> `CatalogoPanel.java` también lo edita **Lobna B**. Como solo modificas una única línea en `mostrarDetalleSeleccionado`, Git fusiona ambos PR automáticamente sin conflictos. Si haces merge **después** de Lobna, ejecuta antes `git pull origin main`.

## 3. Cambios quirúrgicos paso a paso (línea a línea)

### 3.10. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/ValoracionService.java` — **Editar líneas concretas**

En el método `asignarValoracion(...)`, actualiza la línea del mensaje de error:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -26,7 +26,7 @@ public class ValoracionService {
         Juego juego = obtenerJuego(juegoId);
         if (juego.getValoracion() != null) {
             throw new ValidacionException("El juego '" + juego.getTitulo()
-                    + "' ya tiene una valoración asignada (" + juego.getValoracion()
+                    + "' ya tiene una valoración asignada (" + juego.getValoracionEstrellas()
                     + "). Utilice la operación de modificar valoración.");
         }
         juego.setValoracion(valoracion);

```

### 3.11. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Juego.java` — **Editar líneas concretas**

Añade las constantes tras `VALORACION_MAXIMA` y los dos métodos de formateo tras `getJugadoresFormateados()`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -12,6 +12,9 @@ public class Juego {
 
     public static final int VALORACION_MINIMA = 1;
     public static final int VALORACION_MAXIMA = 5;
+    public static final char ESTRELLA_LLENA = '\u2605';
+    public static final char ESTRELLA_VACIA = '\u2606';
+    public static final String TEXTO_SIN_VALORACION = "Sin valoración";
 
     private final int id;
     private final String titulo;
@@ -182,6 +185,27 @@ public class Juego {
         return minJugadores + "-" + maxJugadores;
     }
 
+    /**
+     * Representa una valoración entera (1 a 5) en forma de estrellas enteras.
+     * Ejemplo: 3 -> "★★★☆☆". Si la valoración es nula devuelve "Sin valoración".
+     * Cualquier valor fuera del rango [1, 5] se rechaza con {@link ValidacionException}.
+     */
+    public static String formatearValoracionEstrellas(Integer valoracion) {
+        if (valoracion == null) {
+            return TEXTO_SIN_VALORACION;
+        }
+        validarValoracionOpcional(valoracion);
+        return String.valueOf(ESTRELLA_LLENA).repeat(valoracion)
+                + String.valueOf(ESTRELLA_VACIA).repeat(VALORACION_MAXIMA - valoracion);
+    }
+
+    /**
+     * Devuelve la valoración de este juego representada en estrellas enteras (1 a 5).
+     */
+    public String getValoracionEstrellas() {
+        return formatearValoracionEstrellas(valoracion);
+    }
+
     /**
      * Valida que el número de participantes de una partida se encuentre dentro del rango
      * real de jugadores permitido por este juego (ambos extremos inclusive).

```

### 3.12. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java` — **Editar líneas concretas**

En `mostrarDetalleSeleccionado()`, cambia **solo** esta línea:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -116,7 +116,7 @@ public class CatalogoPanel extends JPanel {
         int filaModelo = tablaJuegos.convertRowIndexToModel(filaVista);
         Juego j = tableModel.getJuegoEn(filaModelo);
         if (j != null) {
-            String val = j.getValoracion() == null ? "Sin valoración" : j.getValoracion() + "/5";
+            String val = j.getValoracionEstrellas();
             lblDetalle.setText(String.format(
                     "ID #%d | %s (%d) | Editorial: %s | Jugadores: %s | Duración: %s | Estado: %s | Valoración: %s",
                     j.getId(), j.getTitulo(), j.getAnioLanzamiento(), j.getEditorial(),

```

### 3.13. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/JuegoTableModel.java` — **Editar líneas concretas**

En `getValueAt(...)`, cambia **solo** el `case 8`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -63,7 +63,7 @@ public class JuegoTableModel extends AbstractTableModel {
             case 5 -> juego.getMaxJugadores();
             case 6 -> juego.getDuracionFormateada();
             case 7 -> juego.getEstado().getEtiqueta();
-            case 8 -> juego.getValoracion() == null ? "Sin valoración" : juego.getValoracion() + " / 5";
+            case 8 -> juego.getValoracionEstrellas();
             default -> "";
         };
     }

```

### 3.14. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java` — **Editar líneas concretas**

Añade los imports, el renderer del `JComboBox`, el texto de la etiqueta y usa estrellas en la selección y mensajes:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -7,12 +7,15 @@ import es.uv.is2.juegos.dominio.excepcion.DominioException;
 import es.uv.is2.juegos.dominio.excepcion.PersistenciaException;
 import es.uv.is2.juegos.presentacion.modelo.JuegoTableModel;
 import java.awt.BorderLayout;
+import java.awt.Component;
 import java.awt.FlowLayout;
 import java.awt.GridLayout;
 import javax.swing.BorderFactory;
+import javax.swing.DefaultListCellRenderer;
 import javax.swing.JButton;
 import javax.swing.JComboBox;
 import javax.swing.JLabel;
+import javax.swing.JList;
 import javax.swing.JOptionPane;
 import javax.swing.JPanel;
 import javax.swing.JScrollPane;
@@ -59,6 +62,17 @@ public class ValoracionesPanel extends JPanel {
         tablaJuegos.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
         tablaJuegos.setAutoCreateRowSorter(true);
 
+        cmbValoracion.setRenderer(new DefaultListCellRenderer() {
+            @Override
+            public Component getListCellRendererComponent(JList<?> list, Object value, int index,
+                                                          boolean isSelected, boolean cellHasFocus) {
+                Object texto = value instanceof Integer valor
+                        ? Juego.formatearValoracionEstrellas(valor) + " (" + valor + ")"
+                        : value;
+                return super.getListCellRendererComponent(list, texto, index, isSelected, cellHasFocus);
+            }
+        });
+
         JPanel panelControles = new JPanel(new GridLayout(3, 1, 6, 6));
         panelControles.setBorder(BorderFactory.createTitledBorder("Gestión de valoraciones (RF-03)"));
 
@@ -72,7 +86,7 @@ public class ValoracionesPanel extends JPanel {
         JButton btnAsignar = new JButton("Asignar valoración");
         JButton btnModificar = new JButton("Modificar valoración");
         JButton btnEliminar = new JButton("Eliminar valoración");
-        filaAcciones.add(new JLabel("Valoración (1-5):"));
+        filaAcciones.add(new JLabel("Valoración (1-5 estrellas):"));
         filaAcciones.add(cmbValoracion);
         filaAcciones.add(btnAsignar);
         filaAcciones.add(btnModificar);
@@ -123,10 +137,7 @@ public class ValoracionesPanel extends JPanel {
             lblValoracionActual.setText("-");
         } else {
             lblJuegoSeleccionado.setText("#" + seleccionado.getId() + " - " + seleccionado.getTitulo());
-            String valTexto = seleccionado.getValoracion() == null
-                    ? "Sin valoración"
-                    : seleccionado.getValoracion() + " / 5";
-            lblValoracionActual.setText(valTexto);
+            lblValoracionActual.setText(seleccionado.getValoracionEstrellas());
             if (seleccionado.getValoracion() != null) {
                 cmbValoracion.setSelectedItem(seleccionado.getValoracion());
             }
@@ -142,7 +153,7 @@ public class ValoracionesPanel extends JPanel {
         Integer valor = (Integer) cmbValoracion.getSelectedItem();
         try {
             Juego actualizado = valoracionService.asignarValoracion(seleccionado.getId(), valor);
-            notificarExito("Valoración asignada: '" + actualizado.getTitulo() + "' tiene ahora " + valor + " / 5.");
+            notificarExito("Valoración asignada: '" + actualizado.getTitulo() + "' tiene ahora " + Juego.formatearValoracionEstrellas(valor) + ".");
         } catch (DominioException | PersistenciaException ex) {
             mostrarError(ex.getMessage());
         }
@@ -157,7 +168,7 @@ public class ValoracionesPanel extends JPanel {
         Integer valor = (Integer) cmbValoracion.getSelectedItem();
         try {
             Juego actualizado = valoracionService.modificarValoracion(seleccionado.getId(), valor);
-            notificarExito("Valoración modificada: '" + actualizado.getTitulo() + "' tiene ahora " + valor + " / 5.");
+            notificarExito("Valoración modificada: '" + actualizado.getTitulo() + "' tiene ahora " + Juego.formatearValoracionEstrellas(valor) + ".");
         } catch (DominioException | PersistenciaException ex) {
             mostrarError(ex.getMessage());
         }

```

## 4. Comprobar que compila

```bash
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw compile          # En Windows: .\mvnw.cmd compile
cd ..
```

Prueba manual: `./mvnw exec:java` → pestaña **Valoraciones**: asigna `3` a un juego → debe verse `★★★☆☆` en la tabla, en *Valoración actual*, en **Catálogo** y en **Filtros**.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/dominio/Juego.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/JuegoTableModel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/CatalogoPanel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/ValoracionesPanel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/aplicacion/ValoracionService.java
git status
git commit -m "feat(valoracion): mostrar la valoración en estrellas enteras (1 a 5)"
git push -u origin feat/valoracion-estrellas
```

Comprueba en el segundo `git status` que **solo** aparecen tus archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/valoracion-estrellas`.
2. Título: `feat: valoración en estrellas enteras (1 a 5)`.
3. **Reviewers → Lobna B.**
4. Tu revisión pendiente: el PR de **Nasir D** (`docs/acuerdos-y-adr-v2`). Comprueba que `requisitos.md` incluye A-19..A-21 y las reglas 14-16, y que `ADR-001-partidas-con-estado.md` coincide con la implementación final.