# Entrega Sesión 2 — Nasir D · Acuerdos v2 y ADR-001

| Dato | Valor |
| --- | --- |
| Rama local | `docs/acuerdos-y-adr-v2` |
| Tarea | Actualizar la tabla de acuerdos con los cambios confirmados tras el BTC y crear el ADR de gestión unificada de partidas con estado |
| Revisor de tu PR | **Younes E** |
| PR que revisas tú | El de **Raghad C** (`feat/valoracion-estrellas`) |

> [!CAUTION]
> **NO subas la carpeta `entregas_sesion2/` a GitHub.** Si la tienes dentro del repositorio, añádela al exclude local con
> `Add-Content .git/info/exclude "entregas_sesion2/"` y **nunca** uses `git add .` sin revisar `git status`.

---

## 1. Crear la rama desde `main` actualizado

Desde la raíz del repositorio (la carpeta que contiene `2026-2027_IS2_PROYECTO_L2_G2/`):

```bash
git checkout main && git pull && git checkout -b docs/acuerdos-y-adr-v2
```

> Si usas Windows PowerShell 5 y `&&` da error, ejecuta las tres órdenes por separado:
> `git checkout main` · `git pull` · `git checkout -b docs/acuerdos-y-adr-v2`

## 2. Resumen de archivos

| Archivo | Acción | Qué se cambia |
| --- | --- | --- |
| `2026-2027_IS2_PROYECTO_L2_G2/doc/requisitos.md` | Editar líneas | Acuerdos A-19..A-21, alcance, RF-01.3 (eliminado), RF-03.5, RF-06, criterios, reglas 14-16 y trazabilidad |
| `2026-2027_IS2_PROYECTO_L2_G2/doc/adr/ADR-001-partidas-con-estado.md` | **Crear archivo nuevo** | Decisión arquitectónica sobre partidas con estado y persistencia única CSV |

## 3. Cambios quirúrgicos paso a paso (línea a línea)

### 3.15. `2026-2027_IS2_PROYECTO_L2_G2/doc/adr/ADR-001-partidas-con-estado.md` — **Crear archivo nuevo**

Crea la carpeta `doc/adr/` y el archivo con el siguiente contenido:

Crea el archivo en esa ruta exacta y pega este contenido completo:

````markdown
# ADR-001: Gestión unificada de partidas con estado (EN_JUEGO / TERMINADO)

- **Estado:** Aceptado
- **Fecha:** 13/12/2026
- **Versión:** v2 (Sesión 2)
- **Acuerdos relacionados:** A-19, A-20, A-21 (`doc/requisitos.md`)
- **Requisitos relacionados:** RF-05, RF-06, RNF-03, RNF-04

## Contexto

Tras el BTC de la Sesión 2 se acordó gestionar el ciclo de vida de cada partida con dos estados
(`EN_JUEGO` y `TERMINADO`), unificando en un único flujo el registro de partidas y su seguimiento:

1. Al iniciar una partida **no** se pide el ganador ni el ID (el ID se genera automáticamente).
2. El ganador (individual, equipo o sin ganador) se solicita **únicamente** al terminar la partida.
3. Solo puede existir **una partida `EN_JUEGO` por juego** (sí pueden coexistir partidas en curso de juegos distintos).

Los otros dos cambios de la v2 (valoración en estrellas, A-19, y eliminación de la búsqueda exacta, A-20)
**no afectan a la arquitectura**.

## Decisión

1. **Se amplía la entidad existente `Partida`** con `EstadoPartida estado` (`EN_JUEGO`, `TERMINADO`).
   - El constructor de 6 parámetros se conserva para compatibilidad (asigna `TERMINADO`).
   - El constructor de 7 parámetros valida que una partida `EN_JUEGO` no tenga ganador.
   - `Partida.terminar(String ganador, TipoGanador tipoGanador)` realiza la transición `EN_JUEGO → TERMINADO` validando la coherencia del ganador.
2. **Repositorio único persistente (`CsvPartidaRepositorio`)**:
   - Se añade `actualizar(Partida)` y `buscarPorId(int)` a `PartidaRepositorio`.
   - `CsvPartidaRepositorio` lee de forma compatible filas heredadas de 7 columnas (tratadas como `TERMINADO`) y escribe 8 columnas incluyendo `"Estado"`.
   - De este modo hay una única fuente de verdad y una única secuencia automática de IDs para todas las partidas.
3. **La regla "una partida en juego por juego" se aplica en `PartidaService.iniciarPartida`**, filtrando por `juegoId`.
4. **Interfaz unificada (`PartidasPanel`)**: un único formulario de inicio de partida (sin campos de ganador ni de ID) y una única tabla de partidas con acciones *Terminar partida* (diálogo modal de ganador) y *Consultar estado* sobre la fila seleccionada.

```mermaid
flowchart LR
    UI["PartidasPanel (Presentación)"] --> S["PartidaService (Aplicación)"]
    S --> R["PartidaRepositorio (Dominio)"]
    R -.-> CSV["CsvPartidaRepositorio (data/partidas.csv)"]
    S --> P["Partida + EstadoPartida (Dominio)"]
```

## Consecuencias

**Positivas**
- Un único repositorio y una única secuencia automática de IDs eliminan duplicidades y desincronizaciones.
- Retrocompatibilidad con `data/partidas.csv` de 7 columnas sin migración manual.
- La regla por juego y la coherencia del ganador viven en dominio/aplicación, no en la interfaz Swing.

**Negativas / riesgos**
- `CsvPartidaRepositorio` pasa a escribir 8 columnas; herramientas externas que asuman exactamente 7 columnas deberían adaptarse.

## Alternativas descartadas

- **Separar un repositorio en memoria del CSV histórico:** duplicaba listas e IDs e impedía ver las partidas terminadas en el historial y en "Juegos jugados en el último año" sin sincronización adicional.
- **Impedir globalmente tener dos partidas en curso:** no refleja el uso real cuando se juega a distintos juegos en paralelo.
- **Pedir el ID manualmente o el ganador al iniciar:** empeora la usabilidad y permite estados incoherentes.
````

### 3.16. `2026-2027_IS2_PROYECTO_L2_G2/doc/requisitos.md` — **Editar líneas concretas**

Aplica exactamente estos bloques de cambio en `doc/requisitos.md`:

Leyenda: líneas con `-` se **borran**, líneas con `+` se **añaden**, y el resto es **contexto** para localizar el punto exacto.

```diff
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\v1_tmp', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'C:\Users\oscar\.gemini\antigravity\brain\105a5702-c62c-4486-b6bf-9e31d72ec372\scratch\diffs_v1\cur_tmp', LF will be replaced by CRLF the next time Git touches it
@@ -13,7 +13,7 @@ A partir de los acuerdos con el cliente, se desarrollan los requisitos del siste
 | A-07 | ¿Qué validaciones se aplican? | Campos obligatorios, año válido, jugadores coherentes, valoración y duración válidas. 24/11/2026 | Se rechazan entradas incorrectas. |
 | A-08 | ¿Dónde se guardan los juegos? | En CSV, conservando los 50 registros iniciales. Con catálogo fijo. 24/11/2026 | Los cambios permanecen después de reiniciar. |
 | A-09 | ¿Qué información contiene una partida? | Juego, participantes, ganador opcional y fecha. 24/11/2026 | Se registra juego, participantes, ganador opcional y fecha. |
-| A-10 | ¿Cómo se consulta un juego? | Por nombre y coincidencia exacta. 24/11/2026. 24/11/2026 | Se devuelve el resultado correspondiente o se informa de que no existe. |
+| A-10 | ¿Cómo se consulta un juego? | Por nombre y coincidencia exacta. 24/11/2026. **Sustituido por A-20 (v2).** | Se devuelve el resultado correspondiente o se informa de que no existe. |
 | A-11 | ¿Qué debe ocurrir ante una consulta inexistente? | Informar de que no se ha encontrado. 24/11/2026 | Se muestra el mensaje correspondiente. |
 | A-12 | ¿Puede haber copias de un juego? | Sí. 24/11/2026 | Para manejar como entidades distintas, los identificadores deben ser únicos. Se rechaza un identificador duplicado. 24/11/2026 |
 | A-13 | ¿Cómo se gestionan los campos vacíos y formatos incorrectos? | No se permiten campos vacíos y se informa de formatos incorrectos. 24/11/2026 | La operación se rechaza con un mensaje de error. |
@@ -23,6 +23,13 @@ A partir de los acuerdos con el cliente, se desarrollan los requisitos del siste
 | A-17 | ¿Se registra fecha y hora? | Se registra la fecha. | Cada partida almacena su fecha. |
 | A-18 | Estado inicial de los juegos | Todos los juegos comenzarán con el estado Disponible. | Al registrar o cargar un juego en el sistema, su estado inicial será automáticamente Disponible, sin que el usuario tenga que seleccionarlo manualmente. |
 
+### Acuerdos v2 (Sesión 2, confirmados tras el BTC)
+| ID | Pregunta o incertidumbre | Respuesta y fecha | Criterio de aceptación |
+| --- | --- | --- | --- |
+| A-19 | ¿Cómo se muestra la valoración? | En estrellas enteras de 1 a 5 (`★☆☆☆☆` … `★★★★★`), no como número. Se mantiene la validación estricta de enteros 1-5 y la opción "Sin valoración". 13/12/2026 | Un juego con valoración 3 se muestra como `★★★☆☆` en catálogo, filtros y valoraciones; un juego sin valorar muestra "Sin valoración"; cualquier valor fuera de 1-5 se rechaza. |
+| A-20 | ¿Se mantienen la búsqueda por nombre exacto y el filtro por nombre parcial? | No. Se elimina la búsqueda por nombre exacto por estar duplicada y se mantiene únicamente el filtro por nombre parcial (insensible a mayúsculas/minúsculas). Sustituye a A-10. 13/12/2026 | La pestaña Catálogo ya no ofrece búsqueda por nombre exacto; la búsqueda por nombre se hace desde Filtros → Nombre y devuelve los juegos cuyo título contiene el texto introducido. |
+| A-21 | ¿Se registra el estado de una partida? | Sí. Una partida asociada a un juego puede estar `EN_JUEGO` o `TERMINADO`. Mientras exista una partida `EN_JUEGO` de un juego no se puede iniciar otra **del mismo juego** (sí de juegos distintos). El ID se genera automáticamente y el ganador se solicita únicamente al pasar a `TERMINADO`. 13/12/2026 | Se puede iniciar una partida (sin pedir ganador ni ID, queda `EN_JUEGO`), terminarla pidiendo el ganador (individual, equipo o sin ganador, pasa a `TERMINADO`) y consultar su estado; pueden coexistir partidas `EN_JUEGO` de juegos distintos. |
+
 ## 1. Descripción del sistema
 
 La aplicación **Gestión de Juegos de Mesa** es un sistema de escritorio desarrollado en Java 21 con interfaz gráfica Java Swing y persistencia local en archivos CSV. Permite gestionar una colección doméstica fija de 50 juegos de mesa: consultar el catálogo, buscar y filtrar juegos, controlar su estado, asignar valoraciones personales y llevar un registro histórico de partidas.
@@ -33,11 +40,12 @@ La aplicación **Gestión de Juegos de Mesa** es un sistema de escritorio desarr
 
 ### Incluido en el alcance
 - Inicialización automática de la persistencia local en `data/` a partir del catálogo inicial de 50 juegos sin sobrescribir datos existentes.
-- Consulta del catálogo completo y búsqueda por nombre exacto.
+- Consulta del catálogo completo (la búsqueda por nombre se realiza mediante el filtro por nombre parcial, ver A-20).
 - Consulta y modificación del estado de cualquier juego entre los cinco estados permitidos.
-- Asignación, modificación y eliminación de valoraciones opcionales (1 a 5).
+- Asignación, modificación y eliminación de valoraciones opcionales (1 a 5), mostradas en estrellas enteras.
 - Filtrado independiente por nombre, valoración, número mínimo de jugadores y número máximo de jugadores.
 - Registro de partidas (con ganador individual, ganador por equipo o sin ganador), consulta de historial por juego y consulta de juegos jugados durante el último año.
+- Gestión de partidas con estado (`EN_JUEGO` / `TERMINADO`): iniciar, terminar y consultar el estado, con un máximo de una partida en juego a la vez.
 - Validación de datos de entrada y protección frente a corrupción de archivos CSV.
 
 ### Fuera del alcance
@@ -60,7 +68,7 @@ La aplicación **Gestión de Juegos de Mesa** es un sistema de escritorio desarr
 ### RF-01. Catálogo de juegos
 - **RF-01.1:** Cargar los 50 juegos iniciales desde el recurso CSV del proyecto e inicializar `data/juegos_de_mesa.csv` si no existe.
 - **RF-01.2:** Mostrar el listado completo de juegos con toda su información (ID, título, editorial, año, mínimo y máximo de jugadores, duración mínima y máxima, estado y valoración).
-- **RF-01.3:** Consultar juegos por nombre exacto (sin distinguir mayúsculas/minúsculas).
+- **RF-01.3:** ~~Consultar juegos por nombre exacto~~ — **Eliminado en v2 (A-20).** La búsqueda por nombre se realiza exclusivamente con el filtro por nombre parcial (RF-04.1).
 - **RF-01.4:** Tratar dos juegos con el mismo título como entidades independientes si poseen identificadores distintos.
 
 ### RF-02. Gestión de estados
@@ -73,6 +81,7 @@ La aplicación **Gestión de Juegos de Mesa** es un sistema de escritorio desarr
 - **RF-03.2:** Modificar una valoración existente dentro del rango 1 a 5.
 - **RF-03.3:** Eliminar la valoración de un juego.
 - **RF-03.4:** Permitir que un juego no tenga valoración (`null` / `Sin valoración`).
+- **RF-03.5 (v2):** Mostrar la valoración en estrellas enteras de 1 a 5 (p. ej. `★★★☆☆` para 3) en lugar de como número (A-19).
 
 ### RF-04. Filtros
 Permitir filtrar los juegos mediante criterios independientes seleccionables:
@@ -89,6 +98,13 @@ Permitir filtrar los juegos mediante criterios independientes seleccionables:
 - **RF-05.4:** Consultar los juegos distintos que se han jugado durante el último año.
 - **RF-05.5:** Mostrar automáticamente la información del juego seleccionado en el `JComboBox` del formulario de registro de partidas (como mínimo nombre del juego, número mínimo de jugadores y número máximo de jugadores), actualizándose automáticamente al cambiar la selección.
 
+### RF-06. Partidas con estado (v2, A-21)
+- **RF-06.1:** Iniciar una partida asociada a un juego del catálogo indicando únicamente número de participantes (dentro del rango del juego) y fecha. El ID se genera automáticamente y la partida se crea en estado `EN_JUEGO` sin ganador.
+- **RF-06.2:** Terminar una partida `EN_JUEGO` solicitando el resultado en ese momento (ganador `Individual`, ganador por `Equipo` o sin ganador), pasando su estado a `TERMINADO`. No se puede terminar una partida ya terminada.
+- **RF-06.3:** Consultar el estado (`EN_JUEGO` / `TERMINADO`) de una partida seleccionada en la tabla unificada de partidas.
+- **RF-06.4:** Regla de negocio por juego: mientras exista una partida `EN_JUEGO` de un juego, no se puede iniciar otra partida **del mismo juego**; sí se permiten partidas `EN_JUEGO` simultáneas de juegos distintos.
+- **RF-06.5:** Gestión unificada en una sola sección de partidas y persistencia compatible en `data/partidas.csv` (ver `doc/adr/ADR-001-partidas-con-estado.md`).
+
 ### Criterios de aceptación (requisitos modificados y nuevos)
 
 | ID | Criterio de aceptación |
@@ -98,6 +114,11 @@ Permitir filtrar los juegos mediante criterios independientes seleccionables:
 | **RF-04.5** | Al seleccionar un criterio en el desplegable de filtros, solo son visibles los campos de ese criterio y permanecen ocultos los del resto; cambiar de criterio actualiza la vista sin abandonar la pestaña. |
 | **RF-05.1** | Al registrar una partida, se aceptan exactamente `minJugadores` y `maxJugadores` del juego seleccionado; si el valor es inferior al mínimo o superior al máximo del juego, se impide el registro y se muestra un mensaje con el rango permitido y el motivo. |
 | **RF-05.5** | Al cargar la pestaña de partidas o cambiar el juego en el `JComboBox`, el panel informativo muestra inmediatamente el nombre del juego, el mínimo de jugadores y el máximo de jugadores sin necesidad de consultar el catálogo. |
+| **RF-01.3 (eliminado)** | La pestaña Catálogo no ofrece búsqueda por nombre exacto; la búsqueda por nombre solo está disponible en Filtros → Nombre (coincidencia parcial). |
+| **RF-03.5** | Una valoración `n` (1 ≤ n ≤ 5) se muestra como `n` estrellas llenas seguidas de `5 - n` estrellas vacías; sin valoración se muestra "Sin valoración"; valores fuera de 1-5 se rechazan. |
+| **RF-06.1 / RF-06.4** | Al iniciar una partida de un juego sin otra en curso de ese juego, se crea en estado `EN_JUEGO` con ID automático y sin ganador; si ya existe una partida `EN_JUEGO` del mismo juego, se rechaza, pero sí se permite iniciar una de un juego distinto. |
+| **RF-06.2** | Al terminar una partida `EN_JUEGO` se solicita el ganador (individual, equipo o sin ganador), pasa a `TERMINADO` y se persiste; terminar una partida ya terminada muestra un error. |
+| **RF-06.3** | Al consultar el estado de una partida seleccionada en la tabla se muestra `En juego` o `Terminado`. |
 
 ---
 
@@ -129,6 +150,9 @@ Permitir filtrar los juegos mediante criterios independientes seleccionables:
 11. **Coherencia de ganador:** Si hay ganador (texto no vacío), el tipo de ganador (`Individual` o `Equipo`) es obligatorio. Si no hay ganador, tanto el ganador como el tipo deben quedar vacíos (`null`).
 12. **Fecha de partida:** Fecha válida en formato ISO `AAAA-MM-DD`, no posterior a la fecha actual.
 13. **Integridad CSV:** Se valida el número de columnas, el cierre de comillas y el formato de cada campo al leer CSV; cualquier error lanza `ValidacionException` o `PersistenciaException` sin corromper los archivos.
+14. **Una sola partida en juego por juego (v2):** No puede haber más de una partida en estado `EN_JUEGO` simultáneamente para el mismo juego; sí pueden coexistir partidas `EN_JUEGO` de juegos distintos.
+15. **Transición de estado de partida y ganador (v2):** Solo se permite `EN_JUEGO → TERMINADO`. Una partida `EN_JUEGO` no tiene ganador; el ganador (individual, equipo o sin ganador) se registra al pasar a `TERMINADO`. Las filas CSV heredadas de 7 columnas se cargan como `TERMINADO`.
+16. **Restricción por estado del juego al iniciar partida (v2):** Solo se puede iniciar una partida si el juego **no** está en estado `Dañado` ni `Prestado`. En cualquiera de esos dos estados, el inicio se rechaza con `ValidacionException`.
 
 ---
 
@@ -141,3 +165,4 @@ Permitir filtrar los juegos mediante criterios independientes seleccionables:
 | **RF-03** | `ValoracionService` | `ValoracionesPanel` | `CsvJuegoRepositorio` | `ValoracionServiceTest`, `JuegoTest` |
 | **RF-04 (RF-04.1–04.5)** | `FiltroJuegosService` | `FiltrosPanel` | `CsvJuegoRepositorio` | `FiltroJuegosServiceTest`, `FiltrosPanelTest` |
 | **RF-05 (RF-05.1–05.5)** | `PartidaService` | `PartidasPanel` | `CsvPartidaRepositorio`, `CsvJuegoRepositorio` | `PartidaServiceTest`, `PartidaTest`, `PartidasPanelTest`, `CsvPersistenciaTest` |
+| **RF-06 (v2)** | `PartidaService` (`iniciarPartida`, `terminarPartida`, `consultarEstadoPartida`, `listarPartidasEnJuego`) | `PartidasPanel` (sección unificada) | `CsvPartidaRepositorio` | `PartidaServiceTest`, `PartidaTest` |

```

## 4. Comprobar que compila

No modificas código Java. Abre ambos `.md` en la vista previa de Markdown de VS Code o GitHub y comprueba que las tablas y el diagrama Mermaid se renderizan correctamente.

## 5. Subir los cambios

```bash
git status
git add 2026-2027_IS2_PROYECTO_L2_G2/doc/requisitos.md 2026-2027_IS2_PROYECTO_L2_G2/doc/adr/ADR-001-partidas-con-estado.md
git status
git commit -m "docs: actualizar acuerdos v2 (A-19..A-21) y añadir ADR-001 partidas con estado"
git push -u origin docs/acuerdos-y-adr-v2
```

Comprueba en el segundo `git status` que **solo** aparecen tus archivos en verde y que `entregas_sesion2/` **no** aparece.

## 6. Pull Request

1. En GitHub: **Compare & pull request** → base `main` ← compare `docs/acuerdos-y-adr-v2`.
2. Título: `docs: acuerdos v2 y ADR-001 de partidas con estado`.
3. **Reviewers → Younes E.**
4. Tu revisión pendiente: el PR de **Raghad C** (`feat/valoracion-estrellas`). Comprueba que la valoración se muestra en estrellas enteras (`★★★☆☆`) en tabla, detalle y desplegable, manteniendo la validación estricta 1-5.