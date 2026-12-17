# 🗺️ mapasOpenLayer

Aplicación web para la **búsqueda y localización de centros educativos de Euskadi** sobre un mapa interactivo construido con **OpenLayers**.

El proyecto permite filtrar los centros por **provincia**, **municipio**, **tipo de centro** y **ciclo formativo de informática**, y muestra los resultados como marcadores sobre un mapa de OpenStreetMap. Al hacer clic en un marcador se despliega una ficha con la información del centro.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![OpenLayers](https://img.shields.io/badge/OpenLayers-1F6B75?style=flat&logo=openlayers&logoColor=white)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat&logo=jquery&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=flat&logo=bootstrap&logoColor=white)

---

## 📋 Descripción

`mapasOpenLayer` es una aplicación AJAX que utiliza OpenLayers para representar centros educativos del País Vasco en un mapa. Los datos de los centros y de los ciclos formativos se cargan desde archivos JavaScript con formato JSON.

La aplicación construye dinámicamente los desplegables de provincia y municipio a partir de los datos disponibles. Después, aplica los filtros seleccionados y dibuja únicamente los centros que cumplen todos los criterios.

Cada centro se representa mediante un marcador. Al pulsarlo, se muestra una ventana emergente con datos como el código del centro, denominación, tipo, dirección, teléfono, correo electrónico y coordenadas.

---

## ✨ Características

- 🗺️ Mapa interactivo basado en OpenLayers y OpenStreetMap.
- 🔎 Búsqueda de centros educativos de Euskadi.
- 🏙️ Filtro por provincia.
- 📍 Filtro por municipio, dependiente de la provincia seleccionada.
- 🏫 Filtro por tipo de centro educativo.
- 💻 Filtro por ciclo formativo de informática.
- 📌 Marcadores generados dinámicamente según los filtros.
- 💬 Ventana emergente con información detallada de cada centro.
- 🎨 Iconos de distinto color según el ciclo formativo seleccionado.
- 📱 Interfaz adaptable gracias a Bootstrap.
- ⚡ Carga de datos mediante archivos JavaScript, sin necesidad de backend.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| HTML5 | — | Estructura de la aplicación |
| CSS3 | — | Estilos del mapa, buscador y ventanas emergentes |
| JavaScript | ES6 | Lógica de filtros, marcadores y eventos |
| OpenLayers | 6.1.1 | Renderizado del mapa y de las capas vectoriales |
| OpenStreetMap | — | Tiles del mapa base |
| jQuery | 2.2.3 | Gestión de popovers |
| Bootstrap | 3.3.6 | Estilos y componentes de interfaz |
| proj4.js | — | Conversión de coordenadas UTM a WGS84 |

---

## 📁 Estructura del proyecto

```text
mapasOpenLayer/
├── .idea/                              # Configuración del IDE (no necesaria para ejecutar)
├── CentrosCilos.json                   # Archivo auxiliar vacío
├── CiclosFormativosInformatica.json    # Datos de ciclos formativos en formato JSON
├── CiclosFormativosInformatica.json.js # Datos de ciclos cargados por la aplicación
├── centrosEducativos.json.js           # Datos de centros educativos cargados por la aplicación
├── firebase-debug.log                  # Registro de depuración de Firebase
├── index.html                          # Página principal y lógica de la aplicación
├── proj4.js                            # Librería de transformación de coordenadas
└── README.md                           # Documentación del proyecto
```

> La aplicación carga `centrosEducativos.json.js` y `CiclosFormativosInformatica.json.js` mediante etiquetas `<script>`. Por eso los datos deben estar disponibles como variables JavaScript globales (`centros` y `ciclos`), no únicamente como JSON puro.

---

## ✅ Requisitos previos

Para ejecutar el proyecto solo necesitas:

1. Un navegador web moderno.
2. Conexión a Internet para cargar las librerías desde CDN y los tiles de OpenStreetMap.
3. Un servidor web local para evitar problemas de carga de archivos.

No se necesita Node.js, npm ni ningún proceso de compilación.

---

## 🚀 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/jsersan/mapasOpenLayer.git
cd mapasOpenLayer
```

### 2. Iniciar un servidor local

Con Python 3:

```bash
python -m http.server 8000
```

También puedes usar **Live Server** en Visual Studio Code o cualquier servidor HTTP estático.

### 3. Abrir la aplicación

Visita:

```text
http://localhost:8000
```

---

## 🧭 Uso

1. Selecciona una **provincia** en el primer desplegable.
2. Elige un **municipio** para acotar la búsqueda.
3. Selecciona un **tipo de centro** si quieres filtrar por titularidad o categoría.
4. Elige un **ciclo formativo de informática** para mostrar solo los centros que lo imparten.
5. Los marcadores se actualizan automáticamente con cada cambio.
6. Haz clic en un marcador para consultar la información del centro.
7. Usa la rueda del ratón o los controles del mapa para hacer zoom y desplazarte.

Los filtros son acumulativos: si seleccionas provincia, municipio y ciclo, solo se mostrarán los centros que cumplan las tres condiciones.

---

## 🔎 Filtros disponibles

### Provincia

Se genera automáticamente a partir del campo `DTERRC` de los centros educativos.

### Municipio

Se genera a partir del campo `DMUNIC` y se actualiza al cambiar la provincia.

### Tipo de centro

Los valores disponibles son:

| Código | Descripción |
|---|---|
| `CIFP` | Centro Integrado de Formación Profesional |
| `CPEIPS` | Centro Privado de Educación Infantil, Primaria y Secundaria |
| `CPES` | Centro Privado de Educación Secundaria |
| `CPFPB` | Centro Privado de Formación Profesional Básica |
| `IES` | Instituto de Educación Secundaria |
| `IMFPB` | Instituto Municipal de Formación Profesional Básica |

### Ciclo formativo

Los ciclos incluidos en los datos son:

- Sistemas Microinformáticos y Redes (SM).
- Administración de Sistemas Informáticos en Red (SI).
- Desarrollo de Aplicaciones Multiplataforma (DAM).
- Desarrollo de Aplicaciones Web (DAW).

---

## 🗃️ Datos de los centros

Cada centro contiene campos como:

| Campo | Descripción |
|---|---|
| `CCEN` | Código del centro |
| `NOM` | Nombre del centro |
| `NOME` | Nombre en euskera |
| `DGENRC` | Denominación genérica |
| `DGENRE` | Denominación genérica en euskera |
| `DMUNIC` | Municipio |
| `DTERRC` | Territorio o provincia |
| `DOMI` | Dirección |
| `CPOS` | Código postal |
| `TEL1` | Teléfono |
| `TFAX` | Fax |
| `EMAIL` | Correo electrónico |
| `COOR_X` | Coordenada X en UTM |
| `COOR_Y` | Coordenada Y en UTM |

Las coordenadas se transforman desde **UTM zona 30** a **WGS84** mediante `proj4` y después a **EPSG:3857**, que es la proyección utilizada por OpenLayers.

---

## ⚙️ Personalización

### Cambiar el centro inicial del mapa

En `index.html`, modifica:

```javascript
var mapLat = 42.8467;
var mapLng = -2.67164;
var mapDefaultZoom = 13;
```

### Cambiar el zoom al aplicar filtros

La función `aniadirMarkers` establece el zoom y el centro:

```javascript
mimapa.getView().setZoom(8);
mimapa.getView().setCenter(ol.proj.fromLonLat([-2.4587807, 43.1145541]));
```

Puedes ajustar ambos valores según el área que quieras mostrar.

### Añadir un nuevo ciclo formativo

Edita `CiclosFormativosInformatica.json.js` y añade un objeto con la estructura:

```javascript
{
    "codcicl": 10005,
    "nom": "Nuevo ciclo formativo",
    "abr": "NC",
    "centros": [10137, 15112, 12648]
}
```

Después, añade el nuevo código y su icono en el `switch` de `aniadirMarkers` si quieres un marcador con color propio.

### Cambiar los iconos de los marcadores

En `index.html`, dentro del `switch` del ciclo:

```javascript
case "10001":
    icono = "https://maps.google.com/mapfiles/kml/pushpin/blue-pushpin.png";
    scale = 0.4;
    break;
```

Puedes sustituir la URL por cualquier imagen compatible o usar un `Style` vectorial de OpenLayers.

### Cambiar el mapa base

Actualmente se utiliza OpenStreetMap:

```javascript
new ol.layer.Tile({
    source: new ol.source.OSM({
        url: "https://a.tile.openstreetmap.org/{z}/{x}/{y}.png"
    })
})
```

Puedes cambiarlo por otra fuente de tiles compatible con OpenLayers.

---

## 🧩 Cómo funciona

1. Al cargar la página se ejecuta `initialize_map()`.
2. Se crea un mapa OpenLayers con una capa de tiles de OpenStreetMap.
3. Se construyen los desplegables de provincias y ciclos a partir de los datos.
4. Al cambiar un filtro se ejecuta `actualizarMapa()`.
5. Se eliminan los marcadores anteriores y se filtran los centros.
6. Para cada centro se convierten sus coordenadas UTM a longitud y latitud.
7. Se crea una `ol.Feature` por centro y se añade a una capa vectorial.
8. Al hacer clic en un marcador se muestra un popover de Bootstrap con la información del centro.

---

## 🧪 Solución de problemas

### El mapa no aparece

- Comprueba que tienes conexión a Internet.
- Verifica que las librerías de OpenLayers, jQuery y Bootstrap se cargan correctamente desde sus CDN.
- Abre la consola del navegador para revisar errores de red o de JavaScript.

### Los marcadores no se muestran

- Confirma que los archivos `centrosEducativos.json.js` y `CiclosFormativosInformatica.json.js` están en la raíz del proyecto.
- Verifica que definen las variables globales `centros` y `ciclos`.
- Revisa que las coordenadas `COOR_X` y `COOR_Y` son válidas.

### Los centros aparecen en una ubicación incorrecta

Las coordenadas se interpretan como **UTM zona 30**. Si los datos utilizan otra zona o otro sistema de referencia, deberás ajustar la cadena de `proj4`:

```javascript
let utm = "+proj=utm +zone=30";
let wgs84 = "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs";
```

### Algunos iconos no cargan

Los iconos de los marcadores se solicitan por HTTP desde `maps.google.com`. En páginas servidas por HTTPS pueden bloquearse por contenido mixto. Sustituye las URL por versiones HTTPS o utiliza iconos locales.

### El popover no se muestra

- Comprueba que jQuery y Bootstrap se cargan antes de usar la aplicación.
- Verifica que el elemento `#popup` existe dentro del mapa.
- Revisa la consola para detectar errores relacionados con `popover`.

### Error al abrir el archivo directamente

Abre el proyecto mediante un servidor local en lugar de usar `file://`. Algunos navegadores bloquean la carga de recursos o scripts locales por motivos de seguridad.

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para proponer una mejora:

1. Haz un fork del repositorio.
2. Crea una rama:

```bash
git checkout -b feature/nueva-funcionalidad
```

3. Realiza tus cambios y confirma:

```bash
git commit -m "Añade nueva funcionalidad"
```

4. Sube la rama:

```bash
git push origin feature/nueva-funcionalidad
```

5. Abre un Pull Request describiendo los cambios.

También puedes abrir un issue para reportar errores o sugerir mejoras.

---

## 📄 Licencia

Este repositorio no incluye actualmente un archivo de licencia. Si deseas publicar el proyecto con una licencia abierta, puedes añadir una, por ejemplo MIT o GPLv3, mediante un archivo `LICENSE`.

---

## 👤 Autor

**jsersan**

- GitHub: [@jsersan](https://github.com/jsersan)
- Repositorio: [mapasOpenLayer](https://github.com/jsersan/mapasOpenLayer)

---

## ⭐ Apoya el proyecto

Si este proyecto te resulta útil, considera darle una estrella en GitHub. ¡Gracias!
