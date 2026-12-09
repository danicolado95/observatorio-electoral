# Atlas Electoral

Atlas interactivo de las elecciones en España. Reúne resultados por circunscripción, seguimiento de encuestas y análisis del electorado a partir del CIS.

**[Abrir el Atlas Electoral](https://danicolado95.github.io/observatorio-electoral/)**

## Fuentes y metodología

| Sección | Fuente y tratamiento |
| --- | --- |
| Mapa | Resultados definitivos del Congreso del 23J publicados en el [BOE](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2023-18907) y [corrección oficial](https://www.boe.es/buscar/doc.php?id=BOE-A-2023-19537). La web carga los resultados y el reparto de escaños de sus JSON versionados. La geometría provincial procede de [Click That ’Hood](https://github.com/codeforgermany/click_that_hood/blob/main/public/data/spain-provinces.geojson). |
| Radar | El gráfico carga el [histórico publicado](https://raw.githubusercontent.com/danicolado95/observatorio-electoral/radar-pruebas/data/radar.json). El flujo combina fuentes de Wikipedia y Electográfica, conserva el último histórico validado y comprueba la integración antes de publicar. Las fechas de campo y las fichas de cada sondeo son la referencia para comparar encuestas. |
| Radiografías, Electorado y Abstención | [Barómetro del CIS de octubre de 2026](https://www.cis.es/es/estudios/barometro-de-octubre-2026), estudio 3582. Las distribuciones de las radiografías usan el peso `PESO` y agrupan por intención directa `INTENCIONGR`. La interfaz muestra bases válidas y efectivas y avisa cuando son pequeñas. Consulta la [metodología de las radiografías](preview-radar/RADIOGRAFIAS-CIS3582.md) y los [scripts de análisis](analisis-cis/scripts/). |
| Evolución de preocupaciones | La serie se sirve desde el [JSON versionado](analisis-cis/datos-procesados/evolucion-preocupaciones.json), con las notas y categorías de cada perspectiva. |

La interfaz acompaña los escenarios hipotéticos y las visualizaciones de demostración con sus avisos. Las distribuciones ponderadas del CIS describen las respuestas del estudio.

## Estructura

| Ruta | Responsabilidad |
| --- | --- |
| `index.html`, `assets/css/` | Entrada de GitHub Pages, navegación por fragmentos y estilos de la portada. |
| `preview-radar/` | Módulos de visualización, estilos por sección, servidor local y pruebas. También conserva su entrada HTML histórica. |
| `radiografias-cis.js`, `data/`, JSON de la raíz | Integración de radiografías y datos que carga la entrada pública. |
| `analisis-cis/` | Proyecto R, código de análisis, resultados exportados y datos procesados. |
| `radar-pruebas/`, `atlas_mapa_*.html` | Vista del radar de pruebas y vistas históricas del mapa con URL propia. |
| `docs/` | Documentación de mantenimiento y recuperación. |
| `.github/workflows/` | Validación diaria en `desarrollo` y publicación de datos en la rama `radar-pruebas` mediante el motor fijado en el workflow. |

## Reproducción local

Desde la raíz de un clon, con Node.js 22 o posterior:

```sh
node preview-radar/serve.cjs
```

Abre [la portada local](http://127.0.0.1:8092/). Leaflet, la geometría, las tipografías y el histórico actualizado del Radar se descargan por red. GitHub Pages sirve los archivos estáticos directamente.

Para ejecutar las pruebas existentes con Microsoft Edge instalado, desde PowerShell:

```powershell
npm.cmd install --prefix ../atlas-qa playwright@1.58.2
$env:NODE_PATH = (Resolve-Path ../atlas-qa/node_modules).Path
node --test preview-radar/tests/evolucion-cis.test.mjs
if ($LASTEXITCODE) { throw 'Fallaron las pruebas de evolución CIS' }
Get-ChildItem preview-radar/tests/*.spec.cjs | ForEach-Object {
    node $_.FullName
    if ($LASTEXITCODE) { throw "Falló $($_.Name)" }
}
```

Para regenerar las radiografías, descarga los microdatos del estudio 3582 y sigue la [guía del proyecto R](analisis-cis/README.md). Git excluye los microdatos originales y los archivos locales de entorno.
