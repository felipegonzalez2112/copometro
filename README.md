# ChinChin 🍸

> Encontrá cócteles que podés preparar con lo que ya tenés en casa.

**ChinChin** es una aplicación web progresiva (PWA) en español para armar una barra personal, descubrir cócteles compatibles y guardar valoraciones. Está pensada con recetas y nombres de ingredientes familiares para Argentina, sin dejar de consultar un catálogo internacional.

La aplicación es completamente estática: no tiene servidor propio, base de datos ni proceso de compilación. El navegador consume la API pública de [24cocktails](https://24cocktails.com/developers.html) y conserva las preferencias del usuario en `localStorage`.

## Contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Arquitectura](#arquitectura)
- [API externa](#api-externa)
- [Requisitos y ejecución local](#requisitos-y-ejecución-local)
- [PWA y almacenamiento local](#pwa-y-almacenamiento-local)
- [Despliegue](#despliegue)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Limitaciones conocidas](#limitaciones-conocidas)

## Características

- Armado de una barra personal mediante buscador, autocompletado y categorías de bebidas e ingredientes.
- Recetario de tragos clásicos, con foco en combinaciones habituales en Argentina.
- Búsqueda de cócteles en dos grupos: los que se pueden preparar y los que requieren un ingrediente más.
- Verificación de ingredientes de las recetas completas para evitar recomendar cócteles incompletos.
- Filtros por bebida base, texto e ingrediente faltante.
- Vista de detalle con medidas, vaso, graduación, método, guarnición e instrucciones cuando están disponibles.
- Favoritos, valoración positiva/negativa, puntaje de una a cinco estrellas y notas personales.
- Temas claro, oscuro o acorde al sistema.
- Uso instalable como PWA y shell de la interfaz disponible sin conexión tras una primera visita correcta.

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Interfaz | HTML5, CSS3 y JavaScript moderno (ES6+) |
| Renderizado | DOM nativo; sin framework ni librerías de UI |
| Datos de cócteles | [24cocktails API](https://24cocktails.com/developers.html) |
| Persistencia local | Web Storage (`localStorage`) |
| Modo offline | Service Worker y Cache Storage |
| Tipografías | Google Fonts: DM Serif Display y Manrope |
| Hosting | GitHub Pages mediante GitHub Actions |

No hay `package.json`, gestor de dependencias, variables de entorno ni pasos de build.

## Arquitectura

```text
Usuario
  │
  ├── Interfaz estática (site/index.html + site/styles.css)
  │       └── Lógica y estado en el navegador (site/app.js)
  │               ├── localStorage: barra, favoritos y tema
  │               ├── caché en memoria: búsquedas y recetas
  │               └── 24cocktails API: búsqueda y detalle de recetas
  │
  └── Service Worker (site/sw.js)
          └── Cache Storage: archivos de la aplicación para uso offline
```

Todo el estado personal permanece en el dispositivo y navegador que se usa. No se envía a un backend de ChinChin.

## API externa

La constante base se define en `site/app.js`:

```text
https://24cocktails.com/api/v1
```

| Operación | Endpoint | Uso en ChinChin |
| --- | --- | --- |
| Buscar por ingredientes | `GET /by-ingredients?have=<ingredientes>&lang=es` | Devuelve grupos de cócteles que se pueden preparar y cócteles a un ingrediente de distancia. |
| Obtener receta | `GET /recipe/<slug>?lang=es` | Obtiene ingredientes completos, cantidades e instrucciones para verificar resultados y mostrar el detalle. |

`<ingredientes>` se arma como una lista separada por comas. Antes de consultar, la app transforma varios nombres locales a los identificadores esperados por la API; por ejemplo, `Ron` también se consulta como `rum,white_rum`, y `Tónica` como `tonic`.

### Flujo de consulta

1. La persona elige uno o más ingredientes.
2. ChinChin construye el parámetro `have` y llama a `by-ingredients` con `lang=es`.
3. Para los resultados inicialmente marcados como preparables, solicita la ficha completa de cada receta.
4. Compara los ingredientes obligatorios contra la barra local y reclasifica los resultados si hace falta.
5. Mantiene las búsquedas y recetas descargadas en memoria durante la sesión para evitar solicitudes repetidas.

Las solicitudes se realizan desde el cliente. Por lo tanto, para buscar recetas nuevas se necesita conexión a Internet y que 24cocktails esté disponible y permita solicitudes desde el navegador.

## Requisitos y ejecución local

Solo se necesita un servidor HTTP estático. No abras `index.html` directamente como archivo: el Service Worker y algunas características web requieren servir el sitio mediante HTTP.

### Opción recomendada: Python

Desde la raíz del repositorio:

```sh
python3 -m http.server 5173 --directory site
```

Luego abrí [http://localhost:5173](http://localhost:5173).

### Alternativa: Node.js

Si preferís usar Node.js, podés iniciar cualquier servidor estático. Por ejemplo:

```sh
npx serve site -l 5173
```

Abrí [http://localhost:5173](http://localhost:5173).

No hace falta instalar dependencias del proyecto. El comando con `npx` puede descargar `serve` si no está disponible en tu equipo.

## PWA y almacenamiento local

Al cargar la aplicación, el navegador registra `site/sw.js`. El Service Worker precachea el shell de la aplicación —HTML, CSS, JavaScript, manifiesto e ícono— y responde desde caché cuando no hay red. Las respuestas de 24cocktails no se incluyen en ese precache, por lo que las búsquedas nuevas no funcionan offline.

Los siguientes datos se guardan solo en el `localStorage` del navegador:

| Clave | Contenido |
| --- | --- |
| `chinchin.theme.v1` | Preferencia de tema: claro, oscuro o sistema. |
| `chinchin.ingredients.v1` | Ingredientes seleccionados para la barra. |
| `chinchin.favorites.v1` | Favoritos, valoración, puntaje y notas. |

Si se borran los datos del sitio desde el navegador, se eliminan esos datos personales. No hay sincronización entre dispositivos ni mecanismo de recuperación.

## Despliegue

El workflow [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) publica la carpeta `site/` en GitHub Pages.

Se ejecuta en estos casos:

- cada `push` a la rama `main`;
- ejecución manual desde la pestaña **Actions** de GitHub.

El flujo usa `actions/upload-pages-artifact` para cargar `site/` y `actions/deploy-pages` para realizar la publicación. Para habilitarlo en un repositorio nuevo, configurá **Settings → Pages → Build and deployment → Source** como **GitHub Actions**.

## Estructura del proyecto

```text
.
├── .github/workflows/deploy.yml  # Publicación automática en GitHub Pages
├── site/
│   ├── index.html                # Documento y metadatos de la aplicación
│   ├── app.js                    # Estado, UI, API de recetas y eventos
│   ├── styles.css                # Estilos responsivos y temas
│   ├── sw.js                     # Service Worker y estrategia de caché
│   ├── manifest.webmanifest      # Metadatos de instalación PWA
│   └── chinchin-icon.svg         # Ícono de la aplicación
└── README.md
```

## Desarrollo

- Para cambiar la API o su versión, actualizá `API_BASE` al inicio de `site/app.js`.
- Para incorporar nombres amigables de ingredientes, actualizá `INGREDIENT_CATALOG` y, cuando corresponda, `INGREDIENT_ALIASES` en `site/app.js`.
- Si modificás archivos que precachea el Service Worker, incrementá el nombre de caché y las versiones de los recursos referenciados en `site/sw.js` para que una instalación existente reciba la actualización.
- Probá al menos una búsqueda con conexión y otra carga sin conexión luego de visitar el sitio; las herramientas de desarrollo del navegador permiten inspeccionar Service Workers y Cache Storage.

## Limitaciones conocidas

- La disponibilidad, los campos y las traducciones de las recetas dependen de 24cocktails.
- Las recetas clásicas incluidas en la interfaz son contenido local y sus medidas son aproximadas.
- El modo offline cubre la interfaz previamente cacheada; no reemplaza la API externa.
- Las preferencias, favoritos y notas no se comparten entre navegadores o dispositivos.

---

Datos de recetas proporcionados por [24cocktails](https://24cocktails.com/). ChinChin no está afiliado con ese servicio.
