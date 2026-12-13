# Entrega Sesión 2 — Younes E · Interfaz unificada de partidas con estado

| Dato | Valor |
| --- | --- |
| Rama local | `feat/partidas-consola` |
| Tarea | Unificar el inicio y el seguimiento de partidas en una sola sección: sin pedir ID ni ganador al iniciar, mostrando estado (`En juego` / `Terminado`), pidiendo el ganador en un diálogo al terminar y permitiendo consultar el estado |
| Revisor de tu PR | **Nasir D** |
| PR que revisas tú | El de **Oscar A** (`feat/partidas-logica`) |

> [!IMPORTANT]
> **Orden de merge obligatorio:** **Oscar A (`feat/partidas-logica`) debe hacer merge a `main` ANTES que tú.** Antes de hacer tu merge final, ejecuta **`git pull origin main`** en tu rama `feat/partidas-consola` y comprueba que compila todo junto con `./mvnw test-compile`.

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b feat/partidas-consola
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b feat/partidas-consola`

## 2. Resumen de archivos

| Archivo | Acción | Qué se cambia |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java` | Editar líneas | Añadir columna *Estado*, método `getPartidaEn(int)` y mostrar `-` en ganador cuando está `En juego` |
| `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java` | Editar líneas | Formulario *Iniciar nueva partida* (sin ganador ni ID), pestaña unificada *Partidas* (con *Terminar partida*, diálogo de ganador y *Consultar estado*) y estado del juego en el panel informativo |

## 3. Cambios quirúrgicos paso a paso (línea a línea)

### 3.17. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java` — **Editar líneas concretas**

Añade la columna `Estado`, el helper `getPartidaEn` y muestra `-` en las columnas de ganador si la partida sigue `En juego`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -13,7 +13,7 @@ import javax.swing.table.AbstractTableModel;
 public class PartidaTableModel extends AbstractTableModel {
 
     private static final String[] COLUMNAS = {
-            "ID", "Juego", "Fecha", "Participantes", "¿Ganador?", "Ganador", "Tipo ganador"
+            "ID", "Juego", "Fecha", "Participantes", "¿Ganador?", "Ganador", "Tipo ganador", "Estado"
     };
 
     private List<Partida> partidas = new ArrayList<>();
@@ -25,6 +25,13 @@ public class PartidaTableModel extends AbstractTableModel {
         fireTableDataChanged();
     }
 
+    public Partida getPartidaEn(int fila) {
+        if (fila < 0 || fila >= partidas.size()) {
+            return null;
+        }
+        return partidas.get(fila);
+    }
+
     @Override
     public int getRowCount() {
         return partidas.size();
@@ -48,9 +55,10 @@ public class PartidaTableModel extends AbstractTableModel {
             case 1 -> nombresJuegos.getOrDefault(p.getJuegoId(), "Juego #" + p.getJuegoId());
             case 2 -> p.getFecha().toString();
             case 3 -> p.getNumeroParticipantes();
-            case 4 -> p.tuvoGanador() ? "Sí" : "No";
-            case 5 -> p.tuvoGanador() ? p.getGanador() : "Sin ganador";
-            case 6 -> p.tuvoGanador() ? p.getTipoGanador().getEtiqueta() : "-";
+            case 4 -> p.estaEnJuego() ? "-" : (p.tuvoGanador() ? "Sí" : "No");
+            case 5 -> p.estaEnJuego() ? "-" : (p.tuvoGanador() ? p.getGanador() : "Sin ganador");
+            case 6 -> p.estaEnJuego() ? "-" : (p.tuvoGanador() ? p.getTipoGanador().getEtiqueta() : "-");
+            case 7 -> p.getEstado().getEtiqueta();
             default -> "";
         };
     }

```

### 3.18. `2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java` — **Editar líneas concretas**

Unifica el formulario de inicio y la tabla de partidas, añade el diálogo modal de ganador al terminar y muestra el estado del juego seleccionado:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -2,6 +2,7 @@ package es.uv.is2.juegos.presentacion;
 
 import es.uv.is2.juegos.aplicacion.CatalogoService;
 import es.uv.is2.juegos.aplicacion.PartidaService;
+import es.uv.is2.juegos.dominio.EstadoPartida;
 import es.uv.is2.juegos.dominio.Juego;
 import es.uv.is2.juegos.dominio.Partida;
 import es.uv.is2.juegos.dominio.TipoGanador;
@@ -30,11 +31,12 @@ import javax.swing.JScrollPane;
 import javax.swing.JTabbedPane;
 import javax.swing.JTable;
 import javax.swing.JTextField;
+import javax.swing.ListSelectionModel;
 
 /**
- * Panel Swing para RF-05: Registro de partidas, consulta del historial por juego
- * y consulta de juegos jugados durante el último año.
- * Responsabilidad asignada al Integrante E.
+ * Panel Swing unificado para RF-05: Iniciar partidas (ID automático, sin ganador al iniciar),
+ * gestionar partidas en curso y terminadas (pidiendo el ganador al pasar a TERMINADO),
+ * consultar historial por juego y juegos jugados durante el último año.
  */
 public class PartidasPanel extends JPanel {
 
@@ -45,12 +47,12 @@ public class PartidasPanel extends JPanel {
     private final JLabel lblInfoJuegoSeleccionado;
     private final JTextField txtParticipantes;
     private final JTextField txtFecha;
-    private final JCheckBox chkSinGanador;
-    private final JTextField txtGanador;
-    private final JComboBox<TipoGanador> cmbTipoGanador;
 
-    private final JComboBox<Juego> cmbJuegoHistorial;
-    private final PartidaTableModel historialTableModel;
+    private final JComboBox<Juego> cmbJuegoFiltro;
+    private final JLabel lblResumenEnJuego;
+    private final PartidaTableModel partidasTableModel;
+    private final JTable tablaPartidas;
+
     private final JuegoTableModel ultimoAnioTableModel;
     private final JLabel lblResumenUltimoAnio;
 
@@ -64,12 +66,12 @@ public class PartidasPanel extends JPanel {
         this.lblInfoJuegoSeleccionado = new JLabel("Seleccione un juego para consultar sus restricciones de jugadores.");
         this.txtParticipantes = new JTextField(8);
         this.txtFecha = new JTextField(LocalDate.now().toString(), 12);
-        this.chkSinGanador = new JCheckBox("Partida sin ganador");
-        this.txtGanador = new JTextField(18);
-        this.cmbTipoGanador = new JComboBox<>(TipoGanador.values());
 
-        this.cmbJuegoHistorial = new JComboBox<>();
-        this.historialTableModel = new PartidaTableModel();
+        this.cmbJuegoFiltro = new JComboBox<>();
+        this.lblResumenEnJuego = new JLabel(" ");
+        this.partidasTableModel = new PartidaTableModel();
+        this.tablaPartidas = new JTable(partidasTableModel);
+
         this.ultimoAnioTableModel = new JuegoTableModel();
         this.lblResumenUltimoAnio = new JLabel(" ");
 
@@ -80,18 +82,18 @@ public class PartidasPanel extends JPanel {
         setLayout(new BorderLayout(10, 10));
         setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
 
-        JPanel panelFormulario = crearPanelRegistro();
+        JPanel panelFormulario = crearPanelInicioPartida();
         JTabbedPane pestanasConsultas = new JTabbedPane();
-        pestanasConsultas.addTab("Historial de partidas", crearPanelHistorial());
+        pestanasConsultas.addTab("Partidas", crearPanelPartidas());
         pestanasConsultas.addTab("Juegos jugados en el último año", crearPanelUltimoAnio());
 
         add(panelFormulario, BorderLayout.NORTH);
         add(pestanasConsultas, BorderLayout.CENTER);
     }
 
-    private JPanel crearPanelRegistro() {
+    private JPanel crearPanelInicioPartida() {
         JPanel panel = new JPanel(new GridBagLayout());
-        panel.setBorder(BorderFactory.createTitledBorder("Registrar nueva partida (RF-05)"));
+        panel.setBorder(BorderFactory.createTitledBorder("Iniciar nueva partida (RF-05)"));
         GridBagConstraints gbc = new GridBagConstraints();
         gbc.insets = new Insets(4, 6, 4, 6);
         gbc.anchor = GridBagConstraints.WEST;
@@ -116,51 +118,50 @@ public class PartidasPanel extends JPanel {
         gbc.gridx = 3;
         panel.add(txtFecha, gbc);
 
+        JButton btnIniciar = new JButton("Iniciar partida");
         gbc.gridx = 0; gbc.gridy = 3; gbc.gridwidth = 4;
-        panel.add(chkSinGanador, gbc);
-
-        gbc.gridwidth = 1;
-        gbc.gridx = 0; gbc.gridy = 4;
-        panel.add(new JLabel("Ganador:"), gbc);
-        gbc.gridx = 1;
-        panel.add(txtGanador, gbc);
-
-        gbc.gridx = 2;
-        panel.add(new JLabel("Tipo ganador:"), gbc);
-        gbc.gridx = 3;
-        panel.add(cmbTipoGanador, gbc);
-
-        JButton btnRegistrar = new JButton("Registrar partida");
-        gbc.gridx = 0; gbc.gridy = 5; gbc.gridwidth = 4;
-        panel.add(btnRegistrar, gbc);
+        panel.add(btnIniciar, gbc);
 
         cmbJuegoRegistro.addActionListener(e -> actualizarInfoJuegoSeleccionado());
-        chkSinGanador.addActionListener(e -> actualizarEstadoCamposGanador());
-        btnRegistrar.addActionListener(e -> registrarPartida());
+        btnIniciar.addActionListener(e -> iniciarPartida());
 
         return panel;
     }
 
-    private JPanel crearPanelHistorial() {
+    private JPanel crearPanelPartidas() {
         JPanel panel = new JPanel(new BorderLayout(8, 8));
         panel.setBorder(BorderFactory.createEmptyBorder(8, 8, 8, 8));
 
-        JPanel barra = new JPanel(new FlowLayout(FlowLayout.LEFT, 8, 4));
-        JButton btnConsultarJuego = new JButton("Consultar historial del juego");
-        JButton btnVerTodas = new JButton("Ver todas las partidas");
-        barra.add(new JLabel("Juego:"));
-        barra.add(cmbJuegoHistorial);
-        barra.add(btnConsultarJuego);
-        barra.add(btnVerTodas);
+        JPanel cabecera = new JPanel(new BorderLayout(4, 4));
+        JPanel barraFiltro = new JPanel(new FlowLayout(FlowLayout.LEFT, 8, 4));
+        JButton btnFiltrarJuego = new JButton("Filtrar por juego");
+        JButton btnVerTodas = new JButton("Ver todas");
+        JButton btnTerminar = new JButton("Terminar partida");
+        JButton btnConsultarEstado = new JButton("Consultar estado");
 
-        JTable tablaHistorial = new JTable(historialTableModel);
-        tablaHistorial.setAutoCreateRowSorter(true);
+        barraFiltro.add(new JLabel("Juego:"));
+        barraFiltro.add(cmbJuegoFiltro);
+        barraFiltro.add(btnFiltrarJuego);
+        barraFiltro.add(btnVerTodas);
+        barraFiltro.add(btnTerminar);
+        barraFiltro.add(btnConsultarEstado);
 
-        panel.add(barra, BorderLayout.NORTH);
-        panel.add(new JScrollPane(tablaHistorial), BorderLayout.CENTER);
+        JPanel barraEstado = new JPanel(new FlowLayout(FlowLayout.LEFT, 8, 2));
+        barraEstado.add(lblResumenEnJuego);
+
+        cabecera.add(barraFiltro, BorderLayout.NORTH);
+        cabecera.add(barraEstado, BorderLayout.SOUTH);
 
-        btnConsultarJuego.addActionListener(e -> consultarHistorialSeleccionado());
+        tablaPartidas.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
+        tablaPartidas.setAutoCreateRowSorter(true);
+
+        panel.add(cabecera, BorderLayout.NORTH);
+        panel.add(new JScrollPane(tablaPartidas), BorderLayout.CENTER);
+
+        btnFiltrarJuego.addActionListener(e -> consultarHistorialSeleccionado());
         btnVerTodas.addActionListener(e -> cargarTodasLasPartidas());
+        btnTerminar.addActionListener(e -> terminarPartidaSeleccionada());
+        btnConsultarEstado.addActionListener(e -> consultarEstadoSeleccionada());
 
         return panel;
     }
@@ -190,11 +191,11 @@ public class PartidasPanel extends JPanel {
             List<Juego> juegos = catalogoService.listarCatalogo();
             mapaNombresJuegos = new HashMap<>();
             cmbJuegoRegistro.removeAllItems();
-            cmbJuegoHistorial.removeAllItems();
+            cmbJuegoFiltro.removeAllItems();
             for (Juego juego : juegos) {
                 mapaNombresJuegos.put(juego.getId(), "#" + juego.getId() + " - " + juego.getTitulo());
                 cmbJuegoRegistro.addItem(juego);
-                cmbJuegoHistorial.addItem(juego);
+                cmbJuegoFiltro.addItem(juego);
             }
             actualizarInfoJuegoSeleccionado();
             cargarTodasLasPartidas();
@@ -223,23 +224,15 @@ public class PartidasPanel extends JPanel {
             return;
         }
         lblInfoJuegoSeleccionado.setText(String.format(
-                "Juego: %s | Mín. jugadores: %d | Máx. jugadores: %d | Duración: %s",
+                "Juego: %s | Estado: %s | Mín. jugadores: %d | Máx. jugadores: %d | Duración: %s",
                 juego.getTitulo(),
+                juego.getEstado().getEtiqueta(),
                 juego.getMinJugadores(),
                 juego.getMaxJugadores(),
                 juego.getDuracionFormateada()));
     }
 
-    private void actualizarEstadoCamposGanador() {
-        boolean sinGanador = chkSinGanador.isSelected();
-        txtGanador.setEnabled(!sinGanador);
-        cmbTipoGanador.setEnabled(!sinGanador);
-        if (sinGanador) {
-            txtGanador.setText("");
-        }
-    }
-
-    private void registrarPartida() {
+    private void iniciarPartida() {
         Juego juegoSeleccionado = (Juego) cmbJuegoRegistro.getSelectedItem();
         if (juegoSeleccionado == null) {
             mostrarError("Debe seleccionar un juego del catálogo.");
@@ -261,36 +254,144 @@ public class PartidasPanel extends JPanel {
         }
 
         try {
-            Partida creada;
-            if (chkSinGanador.isSelected()) {
-                creada = partidaService.registrarPartidaSinGanador(juegoSeleccionado.getId(), participantes, fecha);
-            } else {
-                String ganador = txtGanador.getText();
-                TipoGanador tipo = (TipoGanador) cmbTipoGanador.getSelectedItem();
-                creada = partidaService.registrarPartida(juegoSeleccionado.getId(), participantes, ganador, tipo, fecha);
-            }
+            Partida creada = partidaService.iniciarPartida(juegoSeleccionado.getId(), participantes, fecha);
             txtParticipantes.setText("");
-            txtGanador.setText("");
             cargarTodasLasPartidas();
             cargarJuegosUltimoAnio();
             JOptionPane.showMessageDialog(this,
-                    "Partida #" + creada.getId() + " registrada correctamente para '" + juegoSeleccionado.getTitulo() + "'.",
-                    "Partida registrada",
+                    "Partida #" + creada.getId() + " iniciada para '" + juegoSeleccionado.getTitulo()
+                            + "'. Estado: " + creada.getEstado().getEtiqueta() + ".",
+                    "Partida iniciada",
                     JOptionPane.INFORMATION_MESSAGE);
         } catch (DominioException | PersistenciaException ex) {
             mostrarError(ex.getMessage());
         }
     }
 
+    private void terminarPartidaSeleccionada() {
+        Partida seleccionada = obtenerPartidaSeleccionada();
+        if (seleccionada == null) {
+            mostrarError("Seleccione una partida de la tabla para terminarla.");
+            return;
+        }
+        if (!seleccionada.estaEnJuego()) {
+            mostrarError("La partida #" + seleccionada.getId() + " ya está terminada.");
+            return;
+        }
+
+        ResultadoFinal resultado = pedirResultadoFinal(seleccionada);
+        if (resultado == null) {
+            return;
+        }
+
+        try {
+            Partida terminada = partidaService.terminarPartida(
+                    seleccionada.getId(), resultado.ganador(), resultado.tipoGanador());
+            cargarTodasLasPartidas();
+            cargarJuegosUltimoAnio();
+            String resumenGanador = terminada.tuvoGanador()
+                    ? "Ganador: " + terminada.getGanador() + " (" + terminada.getTipoGanador().getEtiqueta() + ")."
+                    : "Sin ganador.";
+            JOptionPane.showMessageDialog(this,
+                    "Partida #" + terminada.getId() + " terminada. " + resumenGanador,
+                    "Partida terminada",
+                    JOptionPane.INFORMATION_MESSAGE);
+        } catch (DominioException | PersistenciaException ex) {
+            mostrarError(ex.getMessage());
+        }
+    }
+
+    private ResultadoFinal pedirResultadoFinal(Partida partida) {
+        JCheckBox chkSinGanador = new JCheckBox("Partida sin ganador");
+        JTextField txtGanador = new JTextField(18);
+        JComboBox<TipoGanador> cmbTipoGanador = new JComboBox<>(TipoGanador.values());
+
+        chkSinGanador.addActionListener(e -> {
+            boolean sinGanador = chkSinGanador.isSelected();
+            txtGanador.setEnabled(!sinGanador);
+            cmbTipoGanador.setEnabled(!sinGanador);
+            if (sinGanador) {
+                txtGanador.setText("");
+            }
+        });
+
+        JPanel panel = new JPanel(new GridBagLayout());
+        GridBagConstraints gbc = new GridBagConstraints();
+        gbc.insets = new Insets(4, 6, 4, 6);
+        gbc.anchor = GridBagConstraints.WEST;
+
+        String nombreJuego = mapaNombresJuegos.getOrDefault(
+                partida.getJuegoId(), "Juego #" + partida.getJuegoId());
+        gbc.gridx = 0; gbc.gridy = 0; gbc.gridwidth = 2;
+        panel.add(new JLabel("Registrar resultado para la partida #" + partida.getId() + " (" + nombreJuego + "):"), gbc);
+
+        gbc.gridy = 1;
+        panel.add(chkSinGanador, gbc);
+
+        gbc.gridwidth = 1;
+        gbc.gridx = 0; gbc.gridy = 2;
+        panel.add(new JLabel("Ganador:"), gbc);
+        gbc.gridx = 1;
+        panel.add(txtGanador, gbc);
+
+        gbc.gridx = 0; gbc.gridy = 3;
+        panel.add(new JLabel("Tipo ganador:"), gbc);
+        gbc.gridx = 1;
+        panel.add(cmbTipoGanador, gbc);
+
+        int opcion = JOptionPane.showConfirmDialog(
+                this,
+                panel,
+                "Terminar partida #" + partida.getId(),
+                JOptionPane.OK_CANCEL_OPTION,
+                JOptionPane.QUESTION_MESSAGE);
+
+        if (opcion != JOptionPane.OK_OPTION) {
+            return null;
+        }
+
+        if (chkSinGanador.isSelected()) {
+            return new ResultadoFinal(null, null);
+        }
+        return new ResultadoFinal(txtGanador.getText(), (TipoGanador) cmbTipoGanador.getSelectedItem());
+    }
+
+    private void consultarEstadoSeleccionada() {
+        Partida seleccionada = obtenerPartidaSeleccionada();
+        if (seleccionada == null) {
+            mostrarError("Seleccione una partida de la tabla para consultar su estado.");
+            return;
+        }
+        try {
+            EstadoPartida estado = partidaService.consultarEstadoPartida(seleccionada.getId());
+            JOptionPane.showMessageDialog(this,
+                    "La partida #" + seleccionada.getId() + " está en estado: " + estado.getEtiqueta() + ".",
+                    "Estado de la partida",
+                    JOptionPane.INFORMATION_MESSAGE);
+        } catch (DominioException | PersistenciaException ex) {
+            mostrarError(ex.getMessage());
+        }
+    }
+
+    private Partida obtenerPartidaSeleccionada() {
+        int filaVista = tablaPartidas.getSelectedRow();
+        if (filaVista < 0) {
+            return null;
+        }
+        int filaModelo = tablaPartidas.convertRowIndexToModel(filaVista);
+        return partidasTableModel.getPartidaEn(filaModelo);
+    }
+
     private void consultarHistorialSeleccionado() {
-        Juego juego = (Juego) cmbJuegoHistorial.getSelectedItem();
+        Juego juego = (Juego) cmbJuegoFiltro.getSelectedItem();
         if (juego == null) {
-            mostrarError("Seleccione un juego para consultar su historial.");
+            mostrarError("Seleccione un juego para filtrar sus partidas.");
             return;
         }
         try {
             List<Partida> historial = partidaService.consultarHistorialPorJuego(juego.getId());
-            historialTableModel.setDatos(historial, mapaNombresJuegos);
+            partidasTableModel.setDatos(historial, mapaNombresJuegos);
+            actualizarResumenEnJuego();
         } catch (DominioException | PersistenciaException ex) {
             mostrarError(ex.getMessage());
         }
@@ -299,12 +400,23 @@ public class PartidasPanel extends JPanel {
     private void cargarTodasLasPartidas() {
         try {
             List<Partida> partidas = partidaService.listarTodasLasPartidas();
-            historialTableModel.setDatos(partidas, mapaNombresJuegos);
+            partidasTableModel.setDatos(partidas, mapaNombresJuegos);
+            actualizarResumenEnJuego();
         } catch (DominioException | PersistenciaException ex) {
             mostrarError(ex.getMessage());
         }
     }
 
+    private void actualizarResumenEnJuego() {
+        List<Partida> enJuego = partidaService.listarPartidasEnJuego();
+        if (enJuego.isEmpty()) {
+            lblResumenEnJuego.setText("No hay partidas en juego.");
+        } else {
+            lblResumenEnJuego.setText("Partidas en juego actualmente: " + enJuego.size()
+                    + " (solo se permite una partida en curso por juego).");
+        }
+    }
+
     private void cargarJuegosUltimoAnio() {
         try {
             List<Juego> jugados = partidaService.consultarJuegosJugadosUltimoAnio();
@@ -318,4 +430,7 @@ public class PartidasPanel extends JPanel {
     private void mostrarError(String mensaje) {
         JOptionPane.showMessageDialog(this, mensaje, "Error en partidas", JOptionPane.ERROR_MESSAGE);
     }
+
+    private record ResultadoFinal(String ganador, TipoGanador tipoGanador) {
+    }
 }

```

## 4. Comprobar que compila

```bash
git pull origin main
cd 2026-2027_IS2_PROYECTO_L2_G2
./mvnw test-compile     # En Windows: .\mvnw.cmd test-compile
cd ..
```

Prueba manual: `./mvnw exec:java` → pestaña **Partidas e Historial**:
1. Inicia una partida de un juego `Disponible` (sin ID ni ganador) → aparece `En juego` con ID automático.
2. Intenta iniciar otra partida **del mismo juego** → debe bloquearse.
3. Inicia una partida de **otro juego** → debe permitirse simultáneamente.
4. Intenta iniciar una partida de un juego `Dañado` o `Prestado` → debe bloquearse mostrando su estado.
5. Selecciona una fila `En juego` → pulsa **Consultar estado** → pulsa **Terminar partida** y prueba los 3 casos (*Individual*, *Equipo* y *Sin ganador*).

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/modelo/PartidaTableModel.java 2026-2027_IS2_PROYECTO_L2_G2/src/main/java/es/uv/is2/juegos/presentacion/PartidasPanel.java
git status
git commit -m "feat(partidas): unificar interfaz y pedir ganador al terminar"
git push -u origin feat/partidas-consola
```

Comprueba en el segundo `git status` que **solo** aparecen tus archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `feat/partidas-consola`.
2. Título: `feat: interfaz unificada de partidas con estado y ganador al terminar`.
3. **Reviewers → Nasir D.**
4. Antes de pulsar **Merge pull request**, asegúrate de que el PR de **Oscar A** ya está fusionado en `main`, ejecuta `git pull origin main` en tu rama y verifica `./mvnw test-compile`.
5. Tu revisión pendiente: el PR de **Oscar A** (`feat/partidas-logica`). Comprueba que existen `EstadoPartida`, la restricción por juego (no global), la restricción por estado del juego (`Dañado` / `Prestado`), el ID automático y la persistencia compatible en `CsvPartidaRepositorio`.