# atlas-basemap

El **mapa base** del [Atlas Estratégico de España](https://github.com/ArturoVazquez/atlas-estrategico-espana).
Un solo fichero PMTiles que el navegador lee por trozos (*range requests*).

Vive en un repositorio aparte a propósito: el del atlas es un **archivo de citas**
y no debe cargar con 81 MB de binario en su historial.

## Qué es

| | |
|---|---|
| Fichero | `atlas-basemap.pmtiles` — 80,9 MiB |
| Origen | Protomaps Basemap v4.15.1, sobre datos de **OpenStreetMap** |
| Recuadro | `-18.3, 27.5, 4.4, 43.9` — Península, Baleares, **Canarias** y el norte del Magreb |
| Zooms | 0 a **10** |

El recuadro no es arbitrario: es **el mismo que valida el contrato del atlas**
(§7.4), así que el mapa base cubre exactamente el territorio en el que un dato del
atlas puede caer, y ni un grado más.

## Por qué se corta en z10, y por qué eso está bien

Por un límite y por una razón, en ese orden.

**El límite:** GitHub **bloquea cualquier fichero de más de 100 MiB**. A z11 el
extracto pesa 182 MB y a z12, 488 MB. Solo z10 (85 MB) entra.

**La razón:** la geometría que publica el atlas es `paraje` en el mejor caso. Un
fondo al que puedes acercarte hasta ver el tejado **invita a leer el punto como si
estuviera medido al metro**, que es justo lo que la doctrina de precisión del atlas
se propone impedir. Al pasar de z10 MapLibre estira las teselas y el fondo se
vuelve blando — **y esa blandura dice la verdad sobre la precisión del dato**.

Si algún día hace falta más detalle, se regenera con otro `--maxzoom`, se aloja
donde quepa y se cambia una línea en el visor. El visor no se entera.

## Cómo se regenera

Con el [CLI de go-pmtiles](https://github.com/protomaps/go-pmtiles). Extrae del
planeta remoto por *range requests*: **no** hay que descargar los 137 GB.

```sh
pmtiles extract https://demo-bucket.protomaps.com/v4.pmtiles atlas-basemap.pmtiles \
  --bbox=-18.3,27.5,4.4,43.9 \
  --maxzoom=10
```

## Licencia

Los datos son de **OpenStreetMap**, bajo **ODbL**: © colaboradores de
OpenStreetMap. Las teselas las genera **Protomaps** (BSD). El visor del atlas
muestra esa atribución en el mapa, que no es opcional ni decorativa.

Este repositorio no añade licencia propia: no hay obra nueva que licenciar, solo
un recorte.
