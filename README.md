# 📍 GPS Track — Clientes + Mi ubicación GPS

Página web para recorrer y visitar clientes en terreno desde el celular: carga un CSV con coordenadas, muestra tu posición GPS en tiempo real, arma rutas de visita y permite guardar la ubicación de cada cliente directamente en Google Sheets.

**Versión actual:** V1.29 · funciona con **Codigo.gs V1.19**
**Publicada en:** https://bragon34.github.io/gps-traffic-/

---

## ✨ Funciones

### Mapa y GPS
- Posición GPS en tiempo real, con círculo de precisión.
- Mapa de calles (OpenStreetMap) y satelital (Esri), zoom hasta 22.
- Pausa automática del GPS tras 5 min sin movimiento (ahorro de batería) y botón para pausar/reanudar.
- Botón **📋 Copiar lat, lon** de la ubicación actual.
- **⛶ Ampliar mapa** a pantalla completa (el botón "atrás" del celular lo cierra).
- **🔍 Ver todos** (al lado de *Ampliar mapa*): acerca el mapa para que entren todos los puntos visibles (clientes, paradas, clientes del Sheet y tu ubicación). Lo oculto no cuenta.
- Carga de barrios desde **KML/KMZ** (cada barrio con su color).

### Clientes
- Carga de **CSV** con columnas `Nombre, lat, lon` (los encabezados se detectan aunque varíen: `cliente`, `latitud`, `longitud`, `lng`...).
- Cada cliente recibe un **#ID** (número de fila del CSV). El buscador acepta nombre o `#ID`.
- Lista ordenada por distancia, con línea punteada desde tu posición a cada cliente pendiente.
- **Resaltar en la lista:** al tocar la marca de un cliente en el mapa, su fila se resalta y **queda fija** hasta que selecciones otro cliente (no se borra con las actualizaciones del GPS).
- **📋 Visitado (copiar ubicación):** marca al cliente, copia tu ubicación al portapapeles y cambia su pin a rojo. Se puede deshacer o **♻️ Reiniciar visitados**.
- **🔎 Buscar en Sheet** (al lado de Visitado/Deshacer): copia **solo el nombre** del cliente (ignora lo que venga después de un salto de línea, CHAR(10), como la dirección) y lo busca en el panel de Google Sheets (*Buscar por: Nombre*). No marca visitado. Si hay una sola coincidencia queda seleccionada: solo falta **📍 Usar mi GPS → ✅ Guardar**.
- **🗑️ Borrar CSV cargado** (al lado de *Quitar rutas*): quita el CSV guardado, los visitados, las rutas y la navegación en curso. Los trazos y la conexión con Google Sheets se conservan.

### Rutas
- **🧭 Ruta óptima:** orden de visita por calles reales (servidor OSRM gratuito, máx. 40 paradas).
- **🐍 Rutas serpentina:** agrupa los clientes por cercanía y los recorre por franjas, sin volver atrás. Configurable: distancia máx. entre vecinos y mínimo de puntos por ruta. Los puntos aislados van en una ruta aparte.
- **✏️ Mis trazos:** dibujas a mano por dónde caminas y los clientes se ordenan según el trazo. Se pueden reordenar, invertir, editar, guardar con nombre y exportar/importar en KML. También se puede asignar un cliente a un trazo a mano desde su marcador.
- **⏺️ Grabar recorrido:** graba con el GPS por donde caminas de verdad y, al detener, lo guarda como un trazo más ("Recorrido dd/mm hh:mm"), listo para editar y usar con **📍 Ordenar según mis trazos**. Ignora lecturas con precisión peor que 30 m y puntos a menos de 5 m del anterior, y simplifica la línea al guardar. Mientras graba mantiene la pantalla encendida y no pausa el GPS; si la página se recarga, ofrece continuar la grabación.
- Cada ruta se puede ocultar, ver sola, **🛣️ trazar por calles** o abrir en **Google Maps** (siguientes 10 paradas).
- **⏭️ Al final** (en cada cliente de una ruta, junto a *Visitado / Copiar ubicación / Buscar en Sheet*): si por un imprevisto hay que saltar un cliente, lo manda al final de su ruta y **renumera la serpentina** (paradas, orden y distancia) sin rehacerla.
- **Recorrido:** 🚶 a pie (incluye peatonales y escaleras) o 🚗 en carro/moto.

### Navegación (▶ Iniciar ruta)
- Banner tipo Google Maps con la siguiente parada, distancia y flecha de dirección.
- **Aviso de llegada** (radio configurable, 5 m por defecto) con vibración; al tocarlo se marca visitado.
- Botones: ✅ Visitado · ⏭ Saltar · 🎯 Seguirme · ⏹ Terminar.
- Mantiene la pantalla encendida y no pausa el GPS mientras navegas.

### Progreso guardado
Si la página se cierra o recarga, al volver se recuperan: el último CSV, los visitados, las rutas y la navegación en curso.
Cargar el **mismo** CSV conserva los visitados; un CSV **distinto** empieza de cero.

### Google Sheets
Panel **📗 Actualizar GPS en Google Sheets** (hoja **DIGICABLE_FULL**):
1. **Buscar cliente** por **ID (A)**, **Abonado (B)**, **Documento (C)** o **Nombre (D)**, filas 2 a 9999. El botón **✖ Limpiar** vacía el recuadro y los resultados (y quita la marca de *Ver en el mapa*) para empezar otra búsqueda.
2. La **ficha** muestra solo los datos importantes: ID, Abonado, Documento, Nombre, Fecha Contrato, Estatus, Saldo, Suscripción, Precinto, Teléfono, Barrio, Dirección y GPS. Los vacíos salen como **N/A**.
3. Escribe `lat, lon` en la **columna del GPS (O)** de esa fila. Antes verifica que la fila siga teniendo el mismo documento y que la celda no tenga fórmula; después relee la celda para confirmar.
4. **📍 Ver en el mapa** en cada resultado con GPS: centra el mapa en ese cliente. Es un interruptor: al volver a tocarlo (**🙈 Ocultar del mapa**) quita la marca; si tocas otro resultado, la marca salta a ese.
5. **🗺️ Ver clientes en el mapa:** pinta todos los clientes con GPS, con un color por estatus (ACTIVO verde, CORTADO rojo, y un color distinto para cada uno de los demás). La leyenda muestra el **total**, cuántos tienen **GPS** y cuántos **no**, y permite mostrar u ocultar cada estatus. Solo lectura.
6. **📱 Abrir en app Sheets** abre el archivo en la app (Android) o en otra pestaña.

---

## 🗂️ Columnas de DIGICABLE_FULL

| Col | Dato | Col | Dato |
|---|---|---|---|
| A | ID | K | Teléfono |
| B | Abonado | L | link |
| C | Documento | M | Barrio |
| D | Nombre | N | Direccion |
| E | Fecha Contrato | **O** | **GPS** (única columna donde escribe) |
| F | Estatus | P | como llegar |
| G | Saldo | Q | Mensajes |
| H | Suscripción | R | ORD entrega |
| I | Precinto | S | impreso |
| J | IND | | |

Si el orden cambia, se ajusta al inicio de `Codigo.gs` (`COL_ID`, `COL_ABONADO`, `COL_CODIGO`, `COL_NOMBRE`, `COL_ESTATUS`, `COL_BARRIO`, `COL_DIRECCION`, `COL_GPS` y `COLS_FICHA`) sin tocar la página.

---

## 📄 Formato del CSV

```csv
Nombre,gps,lat,lon
Juan Pérez,,7.0926527,-73.1038303
María Gómez,,7.0931200,-73.1042100
```

- Separador: coma. Se aceptan campos entre comillas.
- La columna `gps` intermedia es opcional y se ignora.
- Filas con coordenadas vacías o inválidas aparecen en la lista como ⚠️ pero no en el mapa.

---

## ⚙️ Configurar la conexión con Google Sheets

### 1. Apps Script
1. Abre el Google Sheet (debe ser **hoja de cálculo de Google**, no un `.xlsx` en modo compatible) → **Extensiones → Apps Script**.
2. Pega el contenido completo de `Codigo.gs` (V1.19) en **un solo archivo** del proyecto.
3. Cambia la constante `CLAVE` por una clave propia. Deja `ID_ARCHIVO = ""` si el script está dentro del mismo Sheet.
4. Guarda. Elige cualquier función y dale **▶ Ejecutar** para **autorizar** los permisos (Configuración avanzada → Ir a… → Permitir).

### 2. Implementar como aplicación web
1. **Implementar → Nueva implementación → Aplicación web**.
2. **Ejecutar como:** Yo · **Quién tiene acceso:** Cualquier usuario (sin "con cuenta de Google").
3. Copia la **URL de la aplicación web** (termina en `/exec`).

> Al cambiar el código, actualiza con **Gestionar implementaciones → ✏️ → Versión: Nueva versión → Implementar**. Así el link `/exec` no cambia. Las implementaciones viejas no se eliminan, solo se **archivan** (y su link deja de funcionar).

### 3. En la página
1. Abre el panel de Sheets, pega la URL `/exec` y la clave.
2. Con **👁 Mostrar (1 vez)** puedes revisar lo escrito antes de conectar.
3. **🔌 Conectar** y elige la hoja **DIGICABLE_FULL**. Con "Recordar en este dispositivo" queda guardado solo en ese celular.

> ⚠️ **No escribas la URL ni la clave en el código** (`SHEET_URL_FIJA` / `SHEET_CLAVE_FIJA` deben quedar vacías): la página es pública y cualquiera puede ver su código fuente.

---

## 🛠️ Solución de problemas

| Mensaje | Causa probable | Solución |
|---|---|---|
| **Failed to fetch** | La implementación tiene **Ejecutar como: Usuario que accede** o **Acceso: Cualquier usuario con cuenta de Google**. Google pide iniciar sesión y la página no puede. | **Gestionar implementaciones → ✏️**: Ejecutar como **Yo**, Acceso **Cualquier usuario**, **Nueva versión → Implementar**. |
| **Failed to fetch** (con el acceso bien) | La página usa un link equivocado o viejo (de otro proyecto o de una implementación archivada). | **🗑️ Olvidar URL y clave guardadas** y pegar el link `/exec` copiado desde *Gestionar implementaciones*. |
| **La URL no es la de la Aplicación web** | Se pegó el link del editor, de prueba (`/dev`) o el temporal `googleusercontent`. | Usar la URL de la aplicación web (`.../macros/s/.../exec`). |
| Error de **clave** | La clave no coincide con `CLAVE` del Codigo.gs. | Revisar mayúsculas, espacios y tildes. |
| Aviso de **versión del script** | El Codigo.gs publicado no es V1.19. | Publicar Codigo.gs como *Nueva versión*. |
| "El Apps Script publicado no tiene esta función" | Se usa 🗺️ *Ver clientes en el mapa* con un script anterior a V1.19. | Actualizar a Codigo.gs V1.19 (*Nueva versión*). |
| "Identifier … has already been declared" | El script quedó pegado dos veces (en el mismo archivo o en otro del proyecto). | Dejar una sola copia. |
| El recorrido grabado tiene **huecos o líneas rectas** | Se bloqueó el celular o se cambió de app: el navegador deja de recibir el GPS en segundo plano. | Grabar con la página abierta y la pantalla encendida. Para grabar en segundo plano, usar una app (OsmAnd, Geo Tracker), exportar KML y cargarlo con **📥 Importar KML**. |
| No aparece **Extensiones** | El archivo es un `.xlsx` abierto en Sheets. | **Archivo → Guardar como hoja de cálculo de Google** y trabajar en la copia. |

**Diagnóstico rápido:**
- Abre el link `/exec` en una ventana de **incógnito sin iniciar sesión**. Si responde `{"ok":true,...,"version":"V1.19"}`, el script y el acceso están bien. Si pide iniciar sesión, el acceso está mal.
- En Apps Script → **Ejecuciones**: al conectar desde la página debe aparecer un **doPost** de tipo **Aplicación web**. Abrir el link en el navegador solo genera **doGet**, y un doPost de tipo **Editor** es una ejecución manual.

---

## 🔒 Datos guardados en el celular

Todo se guarda en el `localStorage` del navegador, ligado a la dirección de la página (`bragon34.github.io`):
- Último CSV, visitados, rutas y navegación en curso.
- Trazos actuales y conjuntos de trazos guardados.
- Grabación de recorrido en curso (se borra al detenerla).
- URL y clave del Apps Script (si se marcó "Recordar").

Si cambias la página de dominio o de repositorio, estos datos no pasan a la nueva dirección: exporta antes tus trazos con **📤 Exportar KML**.

---

## 🧩 Tecnologías y servicios

- [Leaflet 1.9.4](https://leafletjs.com/) — mapa.
- [togeojson 0.16](https://github.com/mapbox/togeojson) y [JSZip 3.10](https://stuk.github.io/jszip/) — lectura de KML/KMZ.
- Mapas: OpenStreetMap y Esri World Imagery.
- Rutas: OSRM público (`router.project-osrm.org` en carro, `routing.openstreetmap.de` a pie). Son servidores de demostración gratuitos, pensados para bajo volumen.
- Google Apps Script como puente con Google Sheets.

---

## 📜 Historial de versiones

### V1.29 — El resaltado del cliente en la lista queda fijo

**Archivos:** `index.html` (V1.29) + `Codigo.gs` V1.19 (sin cambios)

- 👆 Arreglado el resaltado al tocar una marca en el mapa: antes "a veces sí, a veces no" porque cada lectura del GPS vuelve a dibujar la lista y borraba la marca. Ahora se guarda el cliente resaltado y se vuelve a aplicar en cada repintado, así que **queda fijo hasta que selecciones otro**.
- ✨ El pulso naranja de aviso aparece solo al momento de seleccionar (ya no parpadea en cada actualización).
- 🔄 El resaltado se borra al cargar otro CSV (los #ID son números de fila y se reutilizan).

---

### V1.28 — Limpiar búsqueda, "Ver en el mapa" que alterna y mover al final de la ruta

**Archivos:** `index.html` (V1.28) + `Codigo.gs` V1.19 (sin cambios)

- ✖ Botón **Limpiar** en la búsqueda del Sheet: vacía el recuadro, los resultados y la selección, y quita la marca de *Ver en el mapa*.
- 📍 **Ver en el mapa** ahora es un interruptor: al tocarlo muestra la marca (**🙈 Ocultar del mapa**) y al volver a tocarlo la quita; tocar otro resultado mueve la marca a ese.
- ⏭️ Botón **Al final** en cada cliente de una ruta (junto a *Visitado*): lo manda al final de su ruta serpentina y la renumera. Útil para saltar un cliente por un imprevisto sin rehacer la ruta.

---

### V1.27 — Tocar una marca resalta su cliente en la lista

**Archivos:** `index.html` (V1.27) + `Codigo.gs` V1.19 (sin cambios)

- 👆 Al tocar la marca de un cliente en el mapa, su fila se resalta en la lista y se desplaza a la vista, de inmediato (sin depender del globo). Si estaba oculto por una búsqueda, se limpia el buscador para poder mostrarlo.

---

### V1.25 — Ruta óptima a pie arreglada

**Archivos:** `index.html` (V1.25) + `Codigo.gs` V1.19 (sin cambios)

- 🧭 **Ruta óptima** pedía al servidor una combinación que OSRM no admite (salida fija sin destino fijo) y el servidor a pie la rechazaba. Ahora calcula el orden con `/trip` y traza el camino con `/route`, así que en modo 🚶 *A pie* usa peatonales, escaleras y senderos.
- ❌ Si falla, el mensaje dice el motivo y el modo (a pie / en carro).

---

### V1.24 — Visitado y Buscar en Sheet separados, Ver todos y Borrar CSV

**Archivos:** `index.html` (V1.24) + `Codigo.gs` V1.19 (sin cambios)

- 📋 **Visitado** vuelve a copiar la ubicación; la búsqueda en el Sheet pasa a su propio botón **🔎 Buscar en Sheet**, que copia solo el nombre (hasta el primer salto de línea).
- 🔍 Botón **Ver todos** junto a *Ampliar mapa*.
- 🗑️ Botón **Borrar CSV cargado** junto a *Quitar rutas*.

---

### V1.23 — Grabar recorrido GPS y Visitado que busca en el Sheet

**Archivos:** `index.html` (V1.23) + `Codigo.gs` V1.19 (sin cambios)

- ⏺️ **Grabar recorrido** en *Mis trazos*: el camino real se guarda como trazo para ajustar la ruta con **📍 Ordenar según mis trazos**.
- ✅ El botón **Visitado** de la lista lateral copiaba el **nombre** y lo buscaba en Google Sheets (en V1.24 se separó en su propio botón).

---

### V1.22 — Buscador y mensajes al armar rutas

**Archivos:** `index.html` (V1.22) + `Codigo.gs` V1.19

- 🔎 Al cargar un CSV nuevo se limpia el buscador, para que no oculte la lista.
- 💬 Mensaje claro de por qué no se puede armar una ruta (sin coordenadas, todos visitados o el buscador los excluye).

---

### V1.21 — Ficha resumida, búsqueda por 4 campos y clientes del Sheet en el mapa

**Archivos:** `index.html` (V1.21) + `Codigo.gs` V1.19

- 📋 Ficha del cliente solo con los datos importantes (ID, Abonado, Documento, Nombre, Fecha Contrato, Estatus, Saldo, Suscripción, Precinto, Teléfono, Barrio, Dirección, GPS); los vacíos como **N/A**.
- 🔎 Buscar cliente por **ID (A)**, **Abonado (B)**, **Documento (C)** o **Nombre (D)**.
- 📍 Botón **Ver en el mapa** en cada resultado con GPS.
- 🗺️ **Ver clientes en el mapa:** todos los clientes con GPS, coloreados por estatus, con leyenda para mostrar u ocultar cada estatus y totales de **con GPS / sin GPS**.

---

### V1.20 — Columnas configurables en Google Sheets

**Archivos:** `index.html` (V1.20) + `Codigo.gs` V1.18

- 📗 La página ya no tiene "AA" fijo: al conectar, el script le indica qué columnas usa y los textos se ajustan solos (ej. "Guardar en O").
- ⚙️ En `Codigo.gs` se configuran `COL_CODIGO` (C), `COL_NOMBRE` (D) y `COL_GPS` (O) sin tocar la página.
- 📁 `ID_ARCHIVO` opcional para conectarse a otro Google Sheet.
- 🗂️ Ajustado a la hoja **DIGICABLE_FULL** (archivo full_empresa): Documento C · Nombre D · GPS O.

---

### V1.19 — Arreglo de conexión ("Failed to fetch")

**Archivo:** `ruta_gps_v1.19.html` · funciona con `Codigo.gs` V1.17 (sin cambios)

- 🗑️ Botón **Olvidar URL y clave guardadas** visible también **sin estar conectado**. Antes, si el link guardado estaba malo, no había forma de borrarlo desde la página.
- ✅ Solo acepta el link de la **Aplicación web** (`.../macros/s/.../exec`). Si se pega el del editor (`/home/projects/...`), el de prueba (`/dev`) o el temporal (`googleusercontent`), avisa cuál se pegó y dónde sacar el correcto.
- 💬 "Failed to fetch" ahora explica qué revisar: implementación activa, acceso *Cualquier usuario*, internet o link viejo guardado.

---

### V1.18 — Navegación de ruta y progreso guardado

**Archivo:** `ruta_gps_v1.18.html` · funciona con `Codigo.gs` V1.17

- ▶ **Iniciar ruta** (serpentina o por trazo): banner tipo Google Maps con la siguiente parada, distancia, flecha de dirección y precisión GPS. Botones ✅ Visitado · ⏭ Saltar · 🎯 Seguirme · ⏹ Terminar.
- 📍 **Aviso de llegada** con vibración (radio configurable, 5 m por defecto). Al tocarlo se marca visitado y se copia la ubicación.
- 🛣️ El camino se pide **una sola vez** al iniciar; si el servidor no responde, se usan líneas rectas.
- 🔆 Pantalla siempre encendida y sin pausa del GPS mientras se navega. Pregunta antes de cerrar o recargar.
- 🔴 Clientes visitados con **pin rojo**; en las rutas, la parada visitada se rellena con el color oscuro de su ruta.
- 〰️ Sin línea punteada hacia visitados ni rutas ocultas; navegando, solo hacia la siguiente parada.
- 💾 **Progreso guardado:** al reabrir se recuperan el CSV, los visitados, las rutas y la navegación en curso. El mismo CSV conserva los visitados; uno distinto empieza de cero.
- ♻️ Botón **Reiniciar visitados**.

---

### V1.14 – V1.17 — Rutas por cercanía, trazos y mejoras de Sheets

*(Resumen de lo que se agregó después de V1.13, según el código de V1.18.)*

- 🐍 **Rutas serpentina:** agrupa clientes por cercanía y los recorre por franjas sin volver atrás. Puntos aislados en una ruta aparte. Cada ruta con color propio; se puede ocultar, ver sola, trazar por calles o abrir en Google Maps (10 paradas). La lista lateral se agrupa por ruta.
- ✏️ **Mis trazos:** dibujar a mano por dónde se camina y ordenar los clientes según el trazo (tolerancia configurable). Reordenar, invertir, editar, renombrar, guardar conjuntos con nombre y exportar/importar KML. Asignar un cliente a un trazo a mano desde su marcador. Los que quedan lejos van a "Sin trazo", con opción de armarles serpentina.
- 🚶 **Recorrido a pie o en carro** para *Ruta óptima*, *Trazar recorrido* y Google Maps.
- 🔍 Zoom del mapa hasta 22.
- 📗 Google Sheets:
  - Buscar por **código (C)** o por **nombre (D)**, con búsqueda mientras se escribe.
  - Ficha con los datos del cliente en los resultados y aviso si AA tiene **fórmula** (no se escribe ahí).
  - El guardado se **verifica** releyendo la celda.
  - **📱 Abrir en app Sheets** (Android) en la hoja de trabajo.
  - **👁 Mostrar (1 vez)**: la URL y la clave se ven una sola vez durante 60 s; al conectar se borran de la pantalla.
  - Aviso si la versión del `Codigo.gs` publicado no coincide con la de la página.

---

### V1.13 — Ocultar URL y clave de conexión

**Archivo:** `index_V1.13.html`

- 🙈 La URL y la clave se escriben en campos **ocultos**. El botón **👁 Mostrar** las deja ver 15 segundos para revisar errores de tipeo.
- 🔒 Al conectar, **se esconde toda la configuración**. Solo se ve "🟢 Conectado".
- ⚙️ Botón **Cambiar conexión** para volver a ver o editar la configuración.
- 🚪 Botón **Desconectar y olvidar**: borra la URL y la clave del dispositivo.
- ☑️ Casilla **Recordar en este dispositivo**. Si la desmarcas, hay que escribir los datos cada vez que se abre la página.

---

### V1.12 — Conexión directa con Google Sheets

**Archivos:** `index_V1.12.html` + `Codigo.gs`

- ❌ Se quitó la opción de subir y descargar el archivo `.xlsx` (V1.11).
- ✅ La página se conecta **directo al Google Sheet en línea** mediante un Apps Script (`Codigo.gs`) publicado como *Aplicación web*.
- 🔎 Busca el cliente por **código en la columna C** (filas 2 a 9999) directamente en el Sheet.
- 📍 Escribe el GPS (`lat, lon`) en la **columna AA** de esa fila. El cambio queda en el Sheet al instante.
- 📑 Permite elegir la **hoja** si el archivo tiene varias.
- 👥 Si el código está **repetido**, muestra todas las filas (con datos de A, B y D) para elegir la correcta.
- ⚠️ Pide confirmación si la celda AA ya tenía un GPS.
- 🛡️ Antes de escribir, verifica que la fila siga teniendo el mismo código (por si alguien movió filas).

---

### V1.11 — Mejoras de uso y Excel local

**Archivo:** `index_V1.11.html`

- 📋 Botón **Copiar lat, lon** junto a la precisión GPS.
- 🔢 **ID consecutivo** (#1, #2, #3…) para cada cliente según el orden del CSV. Se ve en la lista y en el mapa, y el buscador acepta `#ID`.
- ⛶ Botón **Ampliar mapa** en la parte **superior** del mapa (pantalla completa; se cierra con *Reducir mapa* o `Esc`).
- 🧭 **Ruta óptima:** si hay más de 40 clientes, pregunta cuántos de los **más cercanos** incluir (sugiere 20, máximo 40). Ya no incluye clientes visitados.
- 🐞 Corregido: la primera parada aparecía como "Parada 2".
- 🐞 Los clientes se identifican por ID interno (antes por nombre), para evitar confusiones con nombres repetidos.
- 📗 Panel para cargar un `.xlsx`, buscar el código en la columna C, escribir el GPS en AA y descargar el archivo actualizado. *(Reemplazado en V1.12 por la conexión con Google Sheets.)*

---

### V1.10 — Versión base

**Archivo:** `index_V1.10.html`

- 📂 Carga de clientes desde **CSV** (`Nombre, lat, lon`).
- 📡 **GPS en tiempo real** con marcador, círculo de precisión y líneas hacia cada cliente.
- 📋 Lista de clientes **ordenada por distancia** y buscador por nombre.
- ✅ Botón **Visitado** (copia tu ubicación y pasa al siguiente cliente) y **Deshacer**.
- 🗺️ Carga de **barrios en KML/KMZ** con colores por barrio.
- 🛰️ Mapa de **calles o satélite**.
- 🧭 **Ruta óptima** con OSRM (máximo ~40 clientes).
- 🔋 **Pausa automática del GPS** tras 5 minutos sin movimiento, y botón para pausar o reanudar.
