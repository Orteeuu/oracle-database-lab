# Respuestas Lab 7 · E051

## Parte B · C01 · Más sesiones no es más rendimiento

**1.** Con 1 sesión tuve 2,0 llamadas/s y p95 de 749,4 ms. Con 2 sesiones fueron 5,2 llamadas/s y p95 de 607 ms. Con 8 sesiones llegué a 4,2 llamadas/s y p95 de 2569,8 ms. Recomiendo 2 sesiones, porque con 8 se forma mucha cola y no mejora el rendimiento.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210138Z_C01_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210221Z_C01_validar.txt`.

**2.** Con 8 sesiones domina `resmgr:cpu quantum`, con 232 muestras (71,8 %). Significa que las sesiones esperan su turno para usar CPU, porque Oracle Free tiene el límite de 2 CPU (`CPU_COUNT = 2`).  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210139Z_C01_diagnosticar.txt`.

**3.** La ley de Little se cumple aproximadamente usando llamadas/s por tiempo medio: 1 sesión: 2,0 × 0,4697 = 0,94; 2 sesiones: 5,2 × 0,3821 = 1,99; 8 sesiones: 4,2 × 1,8179 = 7,64. Sale aproximadamente 1, 2 y 7,6 sesiones activas.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210222Z_C01_observar.txt`.

## Parte C · C03 · Literales y análisis completos

**1.** Con literales hice 5065 hard parses y tardé 5920 ms en total. Con variables de enlace fueron 28 hard parses y 320 ms. Con `CURSOR_SHARING = FORCE` también fueron 28 hard parses, pero tardó 480 ms. La mejor opción fue usar variables de enlace directamente.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210231Z_C03_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210232Z_C03_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210234Z_C03_observar.txt`.

**2.** FORCE es un puente porque Oracle sustituye los literales automáticamente, pero no arregla el código de la aplicación. En `V$SQL` se ve que los textos diferentes comparten la misma `FORCE_MATCHING_SIGNATURE` (14573098645096361820) y aparecen convertidos en `:"SYS_B_0"`. Lo correcto es que la aplicación use binds.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210231Z_C03_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210234Z_C03_observar.txt`.

## Parte C · C04 · El informe que se desborda a TEMP

**1.** Antes el informe completo tardaba 7950 ms y escribía y leía 5456 bloques de TEMP; la ordenación era de una pasada (`1 PASS`). Después, con AUTO, tardó 1690 ms y no usó TEMP (`OPTIMAL`). El disparador de logon forzaba `WORKAREA_SIZE_POLICY = MANUAL` y `SORT_AREA_SIZE = 1 MB`.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210245Z_C04_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210248Z_C04_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210249Z_C04_observar.txt`.

**2.** El TOP 100 solo tiene que ordenar una parte pequeña de los resultados, por eso necesita poca memoria y queda `OPTIMAL`: tardó 250 ms y no tocó TEMP. El informe completo tiene un millón de filas y necesita mucha más memoria; antes llegaba a usar unos 42,6 MB en TEMP.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210249Z_C04_observar.txt`.

## Parte D · C07 · EXPLAIN PLAN frente al plan real

**1.** El predicado que muestra el problema es `filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`. La columna `CODIGO_POSTAL` es texto, pero la aplicación enviaba el parámetro como NUMBER, así que Oracle convertía la columna en cada fila y no podía usar bien su índice.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210258Z_C07_diagnosticar.txt`.

**2.** V1 hizo 5227 lecturas por búsqueda y tuvo un p95 de 131 ms. V2 bajó a 95 lecturas y 0,8 ms de p95, usando `IX_T6_PED_CP`. EXPLAIN PLAN no vio el problema porque no ejecuta la consulta con el tipo real del bind; el plan real con `DISPLAY_CURSOR` sí lo mostró.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210257Z_C07_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210259Z_C07_validar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210258Z_C07_diagnosticar.txt`.

## Parte D · C08 · E-Rows frente a A-Rows

**1.** Antes el optimizador estimaba 3 clientes, pero había 56 reales. La primera diferencia importante aparece en la línea 3, `TABLE ACCESS BY INDEX ROWID` de CLIENTE: 3 estimadas frente a 56 reales. Después de crear el grupo de columnas estimaba 50, mucho más cerca de las 56 reales.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210303Z_C08_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210304Z_C08_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210305Z_C08_validar.txt`.

**2.** El optimizador trataba CIUDAD y COMUNIDAD como columnas independientes y multiplicaba sus selectividades. Pero están relacionadas: para esa ciudad solo había una comunidad posible. Por eso calculaba unas 3 filas cuando en realidad eran 56. El grupo de columnas le dio información de esa relación.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210303Z_C08_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210305Z_C08_solucionar.txt`.

## Parte E · C12 · Estadísticas obsoletas

**1.** Las estadísticas decían que CARRITO tenía 100 filas, pero en realidad tenía 200100. Antes usaba `NESTED LOOPS` y hacía 212399 lecturas lógicas. Después de recoger estadísticas pasó a `HASH JOIN` y bajó a 5907 lecturas.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210308Z_C12_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210310Z_C12_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210311Z_C12_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210312Z_C12_validar.txt`.

**2.** La tarea automática no lo habría arreglado a tiempo porque recoge estadísticas durante la ventana de mantenimiento, que empezaba a las 22:00, después de la carga. Quien carga los datos debe recoger las estadísticas al terminar la carga, con `DBMS_STATS.GATHER_TABLE_STATS`.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210313Z_C12_observar.txt`.

## Parte E · C13 · El ciclo de estadísticas con red

**1.** Primero puse `PUBLISH = FALSE` y recogí estadísticas pendientes. Lo comprobé en `DBA_TAB_PENDING_STATS`; después activé `optimizer_use_pending_statistics` solo en mi sesión para probarlas. Al ver que la estimación era correcta, publiqué con `PUBLISH_PENDING_STATS` y comprobé `DBA_TAB_STATISTICS` y que ya no quedaban pendientes en `DBA_TAB_PENDING_STATS`. Para volver atrás usé `RESTORE_TABLE_STATS` y revisé `DBA_TAB_STATS_HISTORY`; para bloquear usé `LOCK_TABLE_STATS` y miré `STATTYPE_LOCKED` en `DBA_TAB_STATISTICS`.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210329Z_C13_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210329Z_C13_validar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210340Z_C13_observar.txt`.

**2.** Al intentar recoger estadísticas bloqueadas salió `ORA-20005: object statistics are locked (stattype = ALL)`. Si de verdad hace falta recogerlas, se puede usar `DBMS_STATS.GATHER_TABLE_STATS(..., force => TRUE)`, pero primero hay que decidirlo conscientemente y desbloquear después si corresponde.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210340Z_C13_observar.txt`.

## Parte E · C14 · El índice invisible

**1.** Antes el panel necesitaba 5265 lecturas lógicas por apertura y tardaba 56 ms. Después del índice bajó a 118 lecturas y unos 0,7 ms. Lo probé creando el índice INVISIBLE y activando `optimizer_use_invisible_indexes = TRUE` solo en mi sesión; así las demás sesiones no lo usaban.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210344Z_C14_provocar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210352Z_C14_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210353Z_C14_validar.txt`.

**2.** El redo fue 9007 KB sin el índice y 10403 KB tanto INVISIBLE como VISIBLE. Esto demuestra que un índice invisible también se mantiene cuando se modifican filas; solo cambia si el optimizador lo puede elegir, no el coste de mantenerlo.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210359Z_C14_observar.txt`.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM

**1.** El SLI era la latencia p95 de la búsqueda y el SLO era tenerla por debajo de 20 ms. Antes la p95 era 504,9 ms y después 0,58 ms. Para AWR usé las instantáneas 45 y 46, que cubrían la carga antes del cambio.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210610Z_C17_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210610Z_C17_provocar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210820Z_C17_validar.txt`.

**2.** ASH mostró sobre todo CPU y espera `resmgr:cpu quantum`; AWR señaló la consulta V1 y ADDM destacó el SQL (93,55 % de actividad) y la limitación de CPU. Estas herramientas indicaban dónde estaba el problema, pero no explicaban por sí solas el error del tipo de dato. El único cambio fue usar la versión V2, que recibe el código postal como VARCHAR2 y permite usar el índice.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210614Z_C17_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210615Z_C17_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210820Z_C17_validar.txt`.

## Parte F · C18 · SQL Plan Management

**1.** El lunes el `PLAN_HASH_VALUE` era 1767728868 y hacía 194 lecturas por ejecución. El martes cambió a 2571571058 y subió a 5227 lecturas. Con la línea base volvió al plan del lunes, con 189 lecturas por ejecución.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210838Z_C18_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210843Z_C18_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210844Z_C18_validar.txt`.

**2.** La evolución probó el plan nuevo, pero no lo aceptó porque era peor que la línea base: su rendimiento verificado era 0,16280 veces peor. Queda pendiente corregir las estadísticas de ESTADO, porque la preferencia `SIZE 1` quitó el histograma y esa es la causa de la regresión.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210845Z_C18_observar.txt`.

## Parte G · Incidente 1 · INC-606

- **Síntoma (con números):** La búsqueda V2 dejó de usar el índice y subió a 5295 lecturas por búsqueda.
- **Playbook y pasos seguidos (herramientas y vistas):** Seguí el diagnóstico de índices y plan SQL; revisé `DBA_INDEXES` y el plan de la consulta para ver la visibilidad y el acceso.
- **Causa raíz:** `IX_T6_PED_CP` estaba INVISIBLE, por eso el optimizador no lo elegía.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER INDEX t6.ix_t6_ped_cp VISIBLE;`. Era suficiente para volver a permitir que la V2 usara el índice.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261130T211031Z_INC-606_verificar.txt`: índice VALID y VISIBLE, V2 usando el índice y 101 lecturas.
- **Prevención:** Comprobar `DBA_INDEXES` y el plan real después de cualquier cambio de visibilidad de índices.

## Parte G · Incidente 2 · INC-609

- **Síntoma (con números):** Los informes de T6_APP volvieron a desbordarse a TEMP; la política de memoria estaba en MANUAL y `SORT_AREA_SIZE` era 96 KB.
- **Playbook y pasos seguidos (herramientas y vistas):** Revisé la política de workarea de una sesión nueva, las ejecuciones de workarea y los triggers de logon activos.
- **Causa raíz:** Un trigger de logon cambiaba la memoria de las sesiones de T6_APP y forzaba `WORKAREA_SIZE_POLICY = MANUAL`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Eliminé el disparador de logon (`DROP TRIGGER t6.trg_sesion_aplicacion;`) y comprobé que las sesiones nuevas volvieran a `AUTO`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261130T211107Z_INC-609_verificar.txt`: sesión nueva en AUTO, cero pasadas a TEMP y ningún trigger activo cambiando la memoria.
- **Prevención:** No cambiar parámetros de memoria de las aplicaciones con triggers de logon; comprobar las sesiones nuevas y vigilar `V$SQL_WORKAREA`.

## Parte G · Incidente 3 · INC-610

- **Síntoma (con números):** Varias pantallas web se volvieron lentas; `optimizer_index_cost_adj` estaba en 5700 en FREEPDB1.
- **Playbook y pasos seguidos (herramientas y vistas):** Revisé los parámetros de la PDB, el SPFILE y el plan de la búsqueda V2.
- **Causa raíz:** Se había cambiado el parámetro del optimizador a 5700, haciendo que el optimizador valorase mal los accesos por índice.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** En FREEPDB1 restablecí el parámetro en SPFILE (`ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=SPFILE;`), lo fijé a `100` en memoria (`ALTER SYSTEM SET optimizer_index_cost_adj=100 SCOPE=MEMORY;`) y vacié la shared pool (`ALTER SYSTEM FLUSH SHARED_POOL;`) para recompilar los planes.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261130T211116Z_INC-610_verificar.txt`: valor 100, sin valor propio en SPFILE y V2 usando el índice.
- **Prevención:** Evitar cambios globales de parámetros sin medirlos y registrar siempre el valor anterior y la forma de volver atrás.

## Parte H · Reflexión

**1.** El cambio que más mejoró con poco riesgo fue corregir el tipo del parámetro en la búsqueda de código postal. Las lecturas bajaron de 5240 a 97 por ejecución y la p95 pasó de 504,9 ms a 0,58 ms. No hizo falta crear un índice nuevo ni cambiar parámetros generales, solo corregir el tipo de dato que enviaba la aplicación.  
Evidencia: `docs/bitacora/lab7/evidencia/casos/20261130T210821Z_C17_observar.txt`, `docs/bitacora/lab7/evidencia/casos/20261130T210820Z_C17_validar.txt`.

**2.** No añado un caso opcional porque las evidencias adjuntas no identifican otro caso no evaluable que haya realizado.
