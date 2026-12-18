---
title: "El Niño 2026: prioridades de mapeo para OSM Ecuador"
date: 2026-12-15
summary: "Un proceso semanal que ordena las parroquias del Ecuador según el impacto de El Niño y los vacíos de datos en OpenStreetMap, y produce áreas de mapeo y fichas en español para la comunidad de OSM Ecuador."
tags: ["OpenStreetMap", "Gestión de riesgos", "Datos abiertos", "Ecuador", "El Niño", "Python"]
cover:
    image: "/projects/elninomap/el-nino-mapa-nacional.png"
    alt: "Mapa nacional de parroquias candidatas para mapeo en OpenStreetMap en Ecuador"
    relative: false
---

![Vista nacional: 34 parroquias candidatas por lista, con los totales del corte del 14 de diciembre de 2026](/projects/elninomap/el-nino-mapa-nacional.png)
*El [mapa público](https://felipevaldez.com/mapeo-el-nino-ec/): 34 parroquias candidatas y 133 710 edificaciones por mapear, actualizado cada lunes.*

Construí un proceso semanal, basado en datos abiertos, que indica a la comunidad de OpenStreetMap del Ecuador dónde mapear durante la temporada de El Niño 2026: ordena las parroquias según el impacto reciente de desastres y según cuánto falta por mapear en OSM, y genera áreas de mapeo y fichas listas para usar, en español. El corte del 14 de diciembre de 2026 identificó 34 parroquias candidatas, 14 de ellas prioritarias.

## El problema

Cuando ocurren inundaciones y deslizamientos, quienes responden necesitan datos de edificaciones y vías, y en buena parte del litoral rural del Ecuador esos datos están incompletos en OpenStreetMap. Las campañas de mapeo humanitario, como las que realiza HOT después de una inundación, pueden cerrar esa brecha en pocos días, pero solo si las personas voluntarias mapean los lugares correctos.

Elegir esos lugares suele hacerse de forma improvisada. Los reportes oficiales de eventos del Servicio Nacional de Gestión de Riesgos y Emergencias (SNGR), la cobertura de prensa y los proyectos de mapeo existentes están en sistemas separados, y nadie los revisa en conjunto cada semana. La pregunta que me propuse responder: **¿qué parroquias tienen a la vez un impacto reciente de El Niño y una brecha grande de datos en OSM, y no están cubiertas ya por un proyecto de mapeo?**

## Datos

Todas las fuentes son abiertas o públicas, y el texto completo de las noticias nunca se almacena ni se publica.

| Fuente | Qué aporta |
| --- | --- |
| Reportes de eventos del SNGR | Eventos georreferenciados con afectación a personas, viviendas, infraestructura y vías |
| Cobertura de prensa | Eventos locales que no aparecen en los reportes oficiales (2 201 eventos locales; 255 mencionan una parroquia) |
| Límites administrativos de HDX | Polígonos de parroquias, emparejados con los códigos oficiales de la DPA |
| Edificaciones de Overture Maps | 8,6 millones de edificaciones en todo el país, cerca del 20 % provenientes de OSM, como línea base de lo que existe |
| OpenStreetMap (extracto de Geofabrik) | Edificaciones, vías, cauces, escuelas y establecimientos de salud actuales |
| API del Tasking Manager de HOT | 152 proyectos en Ecuador, para no duplicar campañas recientes |
| Servicios de ortofotos del IGM | Qué zonas tienen imágenes oficiales recientes para mapear |

## Método

La unidad de análisis es la parroquia, y el proceso corre en cuatro etapas cada semana.

1. **Impacto.** Los eventos se ubican en parroquias por sus coordenadas, o por nombre cuando el punto está a más de 20 km del cantón declarado. Las cifras del SNGR y de prensa se combinan tomando el máximo, nunca la suma, y un valor faltante no se trata como cero. Cada componente del impacto (eventos, semanas con afectación, personas, viviendas, infraestructura, km de vías) se convierte en un rango percentil y se combina en un índice de 0 a 100. Se calculan dos ventanas de tiempo: una reciente (últimos 21 días) y la temporada completa desde el 1 de septiembre de 2026.
2. **Brecha de OSM.** En un radio de 1 km alrededor de los eventos reportados, el proceso compara las edificaciones de Overture con las de OSM y revisa la cobertura de vías, lo que da un puntaje de brecha de 0 a 100 (edificaciones con peso 0,7 y vías con 0,3).
3. **Priorización.** Prioridad = impacto × brecha / 100. Salen dos listas: una lista de **recientes** (impacto ≥ 60, brecha ≥ 50) para zonas afectadas ahora, y una lista de **recurrentes** (impacto de temporada ≥ 75, brecha ≥ 50, al menos 4 semanas con afectación). Se descartan las zonas que ya tienen al menos un 50 % mapeado en un proyecto reciente del Tasking Manager, y las zonas con más de 15 000 edificaciones por mapear se marcan como demasiado grandes para una campaña comunitaria.
4. **Áreas de mapeo y fichas.** Para cada candidata, el proceso dibuja un área de mapeo y redacta una ficha de una página en español: resumen del impacto, edificaciones por mapear, proyectos existentes y qué ortofotos del IGM cubren la zona.

![Ficha de Pedro Carbo, Guayas: área de mapeo propuesta, edificaciones por mapear por celda de 1 km y eventos del SNGR](/projects/elninomap/el-nino-ficha-pedro-carbo.png)
*Ficha de Pedro Carbo, Guayas: edificaciones por mapear por celda de 1 km dentro del área propuesta y del área prioritaria, con eventos del SNGR de los últimos 21 días y anteriores.*

Un flujo de GitHub Actions ejecuta toda la cadena cada semana, guarda los resultados y abre un aviso (issue) con las candidatas nuevas y las que salieron de la lista. **La decisión de activar una campaña la toma una persona;** el proceso nunca crea proyectos en el Tasking Manager por su cuenta. Los umbrales se calibraron revisando los resultados, y el código tiene pruebas automatizadas.

## Resultados: corte del 14 de diciembre de 2026

La corrida tomó 25 minutos y produjo 34 parroquias candidatas (20 en la lista de recientes y 28 en la de recurrentes, con superposición), de las cuales 14 son áreas de mapeo prioritarias, cada una con su ficha. Hay imágenes oficiales recientes para 30 de las 34 áreas.

Frente al corte del 12 de diciembre, cinco parroquias entraron a la lista y seis salieron:

| Parroquia (cantón, provincia) | Lista | Edificaciones por mapear | Ortofoto del IGM |
| --- | --- | --- | --- |
| El Salitre (Salitre, Guayas) | Recurrentes | 5 889 | 2026, cobertura 100 % |
| Atuntaqui (Antonio Ante, Imbabura) | Recientes | 5 594 | 2020, 95 % |
| Colimes (Colimes, Guayas) | Recientes y recurrentes | 3 441 | 2025, 100 % |
| Puerto López (Puerto López, Manabí) | Recientes | 3 323 | No hay |
| Chanduy (Santa Elena, Santa Elena) | Recurrentes | 3 032 | 2019, 100 % |

La corrida también revisó 731 capas en 27 servicios de imágenes del IGM y encontró 8 que tocan áreas candidatas pero no cargan en el geoportal del IGM. Esas capas se reportan por separado, lo que sirve como retroalimentación para el proveedor de los datos.

![Panel de detalle de Pedro Carbo con índices, edificaciones por mapear, proyectos cercanos del Tasking Manager y una ortofoto del IGM](/projects/elninomap/el-nino-panel-pedro-carbo.png)
*El panel de cada área reúne para quien organiza los datos clave, los proyectos cercanos del Tasking Manager, las áreas en GeoJSON para descargar y una ortofoto del IGM superpuesta.*

## Uso y próximos pasos

Las fichas están pensadas para la comunidad de OpenStreetMap Ecuador, que decide si abre una campaña y cuándo. Cada ficha reúne en una página lo que necesita quien organiza una campaña: dónde, por qué ahora, cuánto trabajo implica y qué imágenes usar.

Estado: las conversaciones con OSM Ecuador comenzaron en diciembre de 2026 y todavía no se han compartido las primeras fichas.

Próximos pasos:

- Compartir la lista semanal con OSM Ecuador y con el hub de América Latina y el Caribe de HOT durante la temporada de El Niño.
- Medir el efecto: edificaciones agregadas en cada área después de compartir su ficha.
- Adaptar el método a otras amenazas y otros países; los únicos insumos propios del Ecuador son los reportes del SNGR y las imágenes del IGM.

## Habilidades y herramientas

- **Criterio en gestión de riesgos:** definir qué cuenta como impacto, cómo combinar datos oficiales y de prensa, y cuándo una zona es demasiado grande para el voluntariado.
- **Ingeniería de datos geoespaciales:** Python, GeoPandas, DuckDB y osmium sobre datos abiertos a escala nacional (Overture, OSM, HDX), además de la API del Tasking Manager de HOT y servicios de imágenes OGC.
- **Trabajo reproducible y automatizado:** un proceso con pruebas y configuración versionada, que corre cada semana con GitHub Actions.
- **Orientación comunitaria:** resultados en español, diseñados para quienes organizan el voluntariado, con una persona que decide cada campaña.
