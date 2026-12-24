# Análisis de campo

[English](README.md)

Plataforma web para entender un predio rural a partir de datos abiertos y
análisis satelital. El usuario busca un campo por padrón o lo dibuja sobre
el mapa, y recibe los suelos CONEAT, los riesgos del terreno y una lectura
de la productividad histórica. Todo cierra en un informe PDF con fuentes.

> Este repositorio es una descripción pública de un proyecto propio,
> con capturas del flujo de uso. El código fuente no se publica.

## El problema

El productor, el técnico o el consultor necesitan responder preguntas sobre
un campo: *¿cuáles son los suelos?, ¿dónde rinde mejor?, ¿cómo le fue en
años secos?, ¿llueve menos que antes?*. La respuesta vive repartida en
organismos públicos, servicios satelitales y modelos digitales. Juntar esa
información hoy implica cruzar visores, tablas y PDFs; y en el campo, con
señal irregular, no se termina de resolver.

La plataforma consolida ese cruce en una sola pantalla y un solo informe,
para que la consulta deje de tomar una tarde.

## El flujo del usuario

1. **Entrar al mapa.** Se abre un mapa topográfico del país con las capas de
   referencia necesarias (padrones, cursos de agua, caminos).
2. **Marcar el campo.** Dos caminos: buscar un padrón catastral y traerlo
   automáticamente, o dibujar el perímetro sobre el mapa con una
   herramienta de polígonos. En ambos casos el sistema calcula área,
   centroide y bounding box al instante.
3. **Ver los datos.** Un panel lateral muestra los suelos CONEAT con sus
   grupos y aptitud; los riesgos (erosión, anegamiento) por zona; y un
   cálculo de productividad basado en quince años de índices satelitales
   comparados con los campos vecinos.
4. **Exportar.** Un informe PDF con la marca del usuario, el mapa del
   campo, las tablas de suelos, los gráficos de productividad y las
   fuentes citadas de cada dato.

## Capturas

### El análisis de un padrón

![Análisis del padrón 1234 Durazno](docs/screenshots/01-analisis.jpg)

Un padrón rural de 28,4 ha (sección catastral 10, Durazno) abierto en la
plataforma. A la izquierda, el resumen catastral y los **suelos CONEAT**:
índice de productividad 82 (18 % por debajo del promedio del país),
compuesto 71 % por el grupo 8.02a (índice 57) y 29 % por el D10.1 (índice
144). En el panel inferior, la **productividad satelital** del campo
contra los campos de la zona: índice 103 — rinde 3 % más que la zona —,
quince años de verde año a año con las bandas de dispersión, el mapa de
zonas internas del campo (parejo entre las partes altas; los bajos,
52 %, se encharcan y no suman al promedio), y la estacionalidad
comparada contra la zona.

### La cobertura del país

![Mapa del país con suelos CONEAT](docs/screenshots/02-pais.jpg)

El panel de capas desplegado y los suelos CONEAT prendidos sobre todo
Uruguay. Las siete capas disponibles: padrones rurales, caminos y rutas,
cañadas y arroyos, sitios de interés, cobertura del campo, zonas de
productividad y suelos CONEAT, cada una con control de opacidad.

### El detalle del campo

![Detalle de qué hay en el campo](docs/screenshots/03-detalle.jpg)

Más abajo en el mismo padrón, la sección **"Qué hay en el campo"**:
el polígono del predio coloreado por tipo de uso a partir de Dynamic
World y ESA WorldCover. Para este padrón, 100 % campo abierto (pastura,
campo natural o chacra). Se marcan además los entornos relevantes
—en este caso, un espejo de agua sin nombre a 50 m— que son útiles
para decisiones de manejo y de riesgo.

> El branding del producto se reemplazó por una marca neutra en las
> capturas. El padrón 1234 y los datos CONEAT son de dominio público.

## La arquitectura

```
┌──────────────────────┐         ┌──────────────────────┐
│   Web (React + TS)   │         │                      │
│   MapLibre GL        │ ──REST──▶   API (.NET)         │
│   Terra Draw         │         │   Autenticación      │
│   Turf.js            │         │   Padrones / CONEAT  │
│   jsPDF (informe)    │         │                      │
└──────────────────────┘         └────────┬─────────────┘
                                          │
                                          │ POST /productivity
                                          │ (GeoJSON del campo)
                                          ▼
                                 ┌──────────────────────┐
                                 │   Servicio GEE (Py)  │
                                 │   Earth Engine       │
                                 │   MODIS · Sentinel-2 │
                                 │   CHIRPS · WorldCover│
                                 └──────────────────────┘
```

Tres piezas, cada una con su responsabilidad:

**El cliente web** mantiene toda la interacción con el mapa, el dibujo de
polígonos, el cálculo geométrico (área, centroide, bounding box) y la
generación del PDF en el navegador. No le pide nada al backend que pueda
resolver con las bibliotecas ya cargadas.

**La API en .NET** es el guardián del acceso y la puerta a los datos
públicos. Resuelve autenticación, búsqueda de padrones, consulta a las
capas CONEAT y orquesta el pedido al servicio satelital. Cachea lo que
sirve cachear; lo que cambia poco (padrones, catálogos) vive más tiempo en
caché que los cálculos satelitales.

**El servicio Earth Engine en Python** es la pieza más cara. Se aisla en
su propio servicio, sin exposición al navegador, porque corre bajo una
cuenta de servicio con permisos acotados. Recibe el campo en GeoJSON,
hace el cálculo en Earth Engine y devuelve sólo números y una grilla
compacta — no se guarda ninguna imagen satelital.

## El cálculo de productividad

El servicio satelital combina varias fuentes para dar una lectura honesta:

- **Verde histórico (MODIS, 15 años).** NDVI del producto MOD13Q1, 250 m
  de resolución, filtrando píxeles de baja calidad. 15 años alcanzan para
  ver ciclos buenos y malos, sequías incluidas, y mantener el costo
  razonable.
- **Comparación con la zona.** Un anillo de 5 km alrededor del campo, pero
  sólo las celdas de campo abierto (pradera o cultivo, según ESA
  WorldCover). De otro modo la comparación se contamina con monte,
  forestación, agua o ciudad.
- **Lluvia.** CHIRPS pentadal (5 km) por año agrícola, contra la normal
  1991–2020. Separa años secos de años malos "por otra razón".
- **Zonas dentro del campo.** Pico de verde anual (percentil 90 de NDVI
  Sentinel-2, con *Cloud Score+*) en los últimos cinco años. Cada año se
  compara con el resto del mismo campo, así una rotación no sesga el
  resultado.
- **Zonas que no producen o se encharcan.** Monte, agua, construcciones,
  caminos y bajos (detectados por el modelo de elevación Copernicus y por
  Dynamic World) se marcan aparte, para no contaminar el promedio.

El resultado es un mapa suavizado con un degradé continuo de rendimiento
relativo, más tablas anuales de lluvia y verde.

## Decisiones técnicas que valió la pena tomar

- **Todo lo geométrico, en el cliente.** El área, el centroide y la
  bounding box se calculan con Turf en el navegador. Elimina ida y vuelta
  por cada vértice que el usuario mueve.
- **El informe PDF lo hace el cliente.** jsPDF con una banda de marca
  propia. Bajar un servidor de PDF por usuario era una carga desmedida
  para el patrón de uso: un usuario genera un informe y vuelve dentro de
  varias horas.
- **Earth Engine detrás de un servicio propio.** Nunca se le dan tokens
  de Earth Engine al navegador. El servicio Python es el único que los ve,
  y el único que toca Earth Engine. La cuenta de servicio tiene los
  permisos mínimos.
- **Sin imágenes satelitales en reposo.** No se guarda ningún raster. El
  servicio devuelve números y una grilla chica; el navegador la dibuja.
  Reduce costos de almacenamiento y evita problemas de licencia de
  imágenes.
- **PWA.** Instalable como aplicación, con tema propio y pantalla de
  carga. En zonas rurales con conexión intermitente, no tener que
  redescargar la app a cada vuelta es la diferencia entre usarla y no.

## Stack

| Capa | Herramientas |
|---|---|
| Web | React 19, TypeScript, Vite, MapLibre GL, Terra Draw, Turf.js, jsPDF, Radix UI, Tailwind, Sonner, React Router, PWA |
| API | .NET, REST, autenticación por cookie HTTP-only |
| Servicio satelital | Python, Google Earth Engine, HTTP server interno, cuenta de servicio |
| Datos públicos | Catastro (padrones), CONEAT (suelos), IDE Uruguay (cartografía base) |
| Satélites | MODIS (MOD13Q1), Sentinel-2 (Cloud Score+), CHIRPS (lluvia), ESA WorldCover, Dynamic World, Copernicus DEM |
| Despliegue | Docker Compose, Caddy (HTTPS automático), script bash de publicación |

## El proceso

Este fue un proyecto largo construido en varias etapas:

1. **Entender el dominio.** Hablar con técnicos y productores para entender
   qué información se consulta y cuánto duele conseguirla. Resultado: una
   lista corta de preguntas que la plataforma tiene que responder bien.
2. **Primer prototipo.** Un visor con el padrón y CONEAT, sin más. Lo
   suficiente para validar que la gente lo usa. Sin backend propio al
   principio: datos abiertos cargados a mano.
3. **Dibujo y medición.** Agregar el modo "dibujar mi campo", con Terra
   Draw y Turf. Este fue el primer momento en el que la aplicación hace
   algo que no se puede obtener en los visores públicos del Estado.
4. **Análisis satelital.** La pieza más ambiciosa. Primero una prueba de
   concepto con un notebook de Earth Engine; después la migración a
   servicio HTTP y la integración con la API.
5. **Informe PDF y marca.** El cierre: un documento imprimible, con la
   marca del usuario, que condensa lo que vio en pantalla.
6. **PWA y despliegue continuo.** Hacer la aplicación instalable y
   pulirla para que la recarga en el campo no borre el estado de trabajo.

## Qué queda fuera de este repositorio

El código fuente, los datos del cliente, las credenciales de los servicios
satelitales y los identificadores del producto. Si quien lee este
documento necesita evaluar el trabajo con mayor profundidad (código,
decisiones específicas, pruebas, deuda técnica), que me contacte y lo
coordinamos.

## Contacto

nachofagian@gmail.com
