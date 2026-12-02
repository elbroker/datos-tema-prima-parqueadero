# Arriendo con parqueadero

**English:** Parking space rental premium in Colombia

Datos abiertos (CC BY 4.0) de [Aptología](https://www.aptologia.com). Este repositorio copia el dataset tal como se publica en la página original:

**https://www.aptologia.com/estudios/temas/prima-parqueadero**

19 CSV, 505 filas. Corte noviembre de 2026. Metodología: https://www.aptologia.com/datos/metodologia

Cita sugerida: Aptología (2026). Arriendo con parqueadero [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/temas/prima-parqueadero. Licencia CC BY 4.0.

Contacto: mauro@aptologia.com

---

# Arriendo con parqueadero

**English:** Parking space rental premium in Colombia

Datos abiertos publicados por [Aptología](https://www.aptologia.com) — servicio colombiano de búsqueda de vivienda. Página original del dataset: **[https://www.aptologia.com/estudios/temas/prima-parqueadero](https://www.aptologia.com/estudios/temas/prima-parqueadero)**

## Descripción (ES)
¿Cuánto más cuesta arrendar una vivienda con parqueadero? Se usan solo los avisos que dicen cuántos parqueaderos tienen: «con» es uno o más, «sin» es cero. Cobertura: país, ciudad, barrio. Fuente: Avisos recopilados por Aptología.

- Cobertura geográfica: Colombia
- Cobertura temporal / corte: 2026-11-14
- Archivos: 19 CSV (505 filas en total)
- Variables: `estudio`, `nivel`, `lugar`, `nombre`, `segmento`, `prima_comparable`, `cuota_con`, `mediana_con`, `mediana_sin`, `avisos`, `avisos_con`, `avisos_sin`

## Description (EN)
Parking space rental premium in Colombia. Open data published by Aptología, a Colombian home-search service, built from the rental and for-sale listings it collects nightly from the main Colombian real-estate portals and agencies (deduplicated), and/or from official open cadastral data (UAECD Bogotá, IGAC and municipal cadastres). Figures are medians of **asking** prices, not signed contracts, and each row carries `n`, the number of listings or parcels behind it. Original page: https://www.aptologia.com/estudios/temas/prima-parqueadero

## Metodología / Methodology
- Avisos de arriendo y venta recorridos cada noche en los principales portales e inmobiliarias de Colombia; un mismo inmueble publicado varias veces cuenta una sola vez (dirección, área, precio y huella de fotos).
- Es **precio pedido**, no precio firmado; el arriendo se toma sin administración cuando el aviso la separa. Se descartan precios o áreas imposibles.
- Se usa la **mediana**, no el promedio. Cada cifra trae `n`. Un lugar solo aparece con datos suficientes (15+ avisos por barrio; mínimos declarados en el catastro).
- Catastro: UAECD (Bogotá), IGAC (catastro multipropósito) y catastros de Medellín, Cartagena, Bucaramanga, Pereira y Floridablanca. Nunca se publican datos de un predio o propietario: solo agregados.
- No mide el precio final negociado, los inmuebles sin aviso en internet ni el estado de cada inmueble.
- Metodología completa: https://www.aptologia.com/datos/metodologia

## Archivos y fuente exacta / Files and exact source
| Archivo | URL de origen en aptologia.com | Nota de la fuente |
|---|---|---|
| `data/prima-parqueadero.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__armenia.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/armenia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__barranquilla.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/barranquilla | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__bello.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/bello | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__bogota.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/bogota | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__bucaramanga.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/bucaramanga | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__cali.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/cali | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__cartagena.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/cartagena | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__chia.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/chia | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__cucuta.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/cucuta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__envigado.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/envigado | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__itagui.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/itagui | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__la-estrella.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/la-estrella | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__manizales.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/manizales | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__medellin.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/medellin | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__pereira.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/pereira | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__rionegro.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/rionegro | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__sabaneta.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/sabaneta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |
| `data/prima-parqueadero__santa-marta.csv` | https://www.aptologia.com/estudios/temas/csv/prima-parqueadero/santa-marta | Fuente: Aptologia (https://www.aptologia.com), avisos de vivienda recopilados en los portales de Colombia. © Aptologia. Si usas estos datos, cita a Aptologia. Corte 2026-11-14. |

## Licencia / License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Úsalo citando «Fuente: Aptología» con enlace a https://www.aptologia.com/estudios/temas/prima-parqueadero.

## Cita sugerida / Suggested citation
Aptología (2026). Arriendo con parqueadero [dataset]. Aptología, Bogotá, Colombia. https://www.aptologia.com/estudios/temas/prima-parqueadero. Licencia CC BY 4.0.

## Enlaces / Links
- Dataset: https://www.aptologia.com/estudios/temas/prima-parqueadero
- Centro de datos de Aptología: https://www.aptologia.com/datos
- Metodología: https://www.aptologia.com/datos/metodologia
- Contacto: mauro@aptologia.com
