# Bogotá bajo tierra

Mapa de la edad y el material de las redes de acueducto, alcantarillado sanitario y alcantarillado pluvial de Bogotá, tramo por tramo, hecho con la información geográfica que publica la Empresa de Acueducto y Alcantarillado de Bogotá (EAAB).

**Ver el mapa:** https://jonathant-pub.github.io/edades-redes-eaab/

![Bogotá bajo tierra](vista-previa.png)

> Ejercicio académico personal. No es una herramienta producida por la EAAB, no fue revisado por la empresa y no representa su posición. La información corresponde a la que la EAAB publica en sus servicios geográficos.

## Qué muestra

Cada línea es un tramo de tubería coloreado por los años que lleva desde su instalación o por su material. Se puede pasar de un sistema a otro (acueducto, sanitario, pluvial), resaltar una clase de la leyenda, apagar redes (matriz, menor, troncal, local, box culverts) y hacer clic en un tramo para ver su ficha.

El panel calcula las cifras de toda la ciudad o de un sector hidráulico o una subcuenca, y ordena esas zonas según la proporción o los kilómetros de red con 30, 40, 50, 60 o 70 años o más, o según el material que se elija. La idea es ver dónde se concentran las redes antiguas o ciertos materiales, como el asbesto cemento, y plantear preguntas sobre dónde convendría priorizar la renovación.

El resultado se descarga como póster en PNG, como resumen por zona en CSV o como lista de los tramos de la zona elegida.

## Cómo se prepararon los datos

Los datos se descargan una sola vez con `preparar.html`, que corre en el navegador (Chrome o Edge) y consulta los servicios públicos de la EAAB:

- `RedAcueducto/MapServer`: red matriz, red menor y sectores hidráulicos (con `RedAcueducto2019/FeatureServer` como respaldo).
- `AlcantarilladoSanitario2021/MapServer`: red troncal, red local, box culverts y subcuencas.
- `AlcantarilladoPluvial2021/MapServer`: red troncal, red local, box culverts y subcuencas.

De cada tramo se toman la geometría y los campos `FECHAINSTALACION`, `DOMMATERIAL`, `DOMDIAMETRONOMINAL` (o `BASE` en los box culverts) y `DOMESTADOENRED`. Los nombres de los materiales salen de los dominios de cada capa y se agrupan en familias (asbesto cemento, hierro fundido, hierro dúctil, acero y otros metales, concreto, gres, ladrillo y mampostería, PVC, polietileno y otros materiales). No se incluyen las acometidas ni las líneas laterales, tampoco los tramos virtuales. Cada tramo queda en el sector o la subcuenca donde cae su punto medio.

La versión publicada se preparó el 4 de diciembre de 2026: 540.643 tramos, 8.892 km de acueducto, 7.207 km de alcantarillado sanitario y 3.448 km de alcantarillado pluvial, con 45 sectores hidráulicos, 101 subcuencas sanitarias y 36 subcuencas pluviales.

La página guarda el avance en el navegador: si se interrumpe, «Continuar» retoma desde el último bloque descargado. Tiene una opción de zona de prueba (2 km alrededor de la Plaza de Bolívar) para revisar que todo funcione antes de bajar la ciudad completa.

## Archivos

- `index.html`: el mapa.
- `datos-indice.json`: fecha de preparación, servicios consultados, redes, diccionario de materiales, totales y lista de archivos.
- `datos-1.bin`, `datos-2.bin`, …: los tramos con su año, material, diámetro, estado y zona, en un formato comprimido propio (coordenadas a 0,25 m).
- `zonas.bin`: polígonos de los sectores hidráulicos y las subcuencas.
- `vista-previa.png`: imagen que muestran los buscadores y las redes al compartir el enlace. Se genera desde el mismo mapa, en la sección «Datos».

`preparar.html` no hace falta en el repositorio: se usa en el equipo para producir los archivos de datos.

## Particularidades de los datos

- **El año 1900 es un valor de relleno.** En el alcantarillado sanitario 2.392 km (un tercio de la red) y en el pluvial 1.104 km traen 1900 como fecha de instalación, y ningún tramo cae entre 1901 y 1909. El mapa los cuenta como sin fecha; en el acueducto son 17,9 km.
- **Box culverts pluviales repetidos.** Las capas Box Culvert Troncal Pluvial y Box Culvert Local Pluvial del servicio devuelven los mismos 1.508 tramos (87 km). Se cuentan una sola vez, como box culvert troncal.
- **Subcuencas partidas.** Algunas subcuencas vienen en varios polígonos con el mismo nombre; el mapa las une para que cada una aparezca una sola vez en las cifras y en el orden de priorización.
- Se descartaron 700 tramos con coordenadas fuera de Bogotá y 526 tramos virtuales.

## Alcance

La fecha de instalación registrada puede corresponder a la incorporación del tramo al sistema y no siempre a la obra original. La edad por sí sola tampoco dice en qué estado está una tubería: el mapa no reemplaza los diagnósticos ni los planes de renovación de la EAAB.

## Referencias

- Empresa de Acueducto y Alcantarillado de Bogotá (EAAB). Servicios geográficos `RedAcueducto`, `AlcantarilladoSanitario2021` y `AlcantarilladoPluvial2021`, en https://www.acueducto.com.co/wassigue/arcgis/rest/services
- Smith, N. y van der Walt, S. Paleta *inferno* de matplotlib, base de la escala de edad.
- Leaflet 1.9.4 (licencia BSD-2) y tipografía Barlow de Jeremy Tribby (licencia SIL Open Font).

## Autor

**Jonathan Tagua**  
Ingeniero Catastral y Geodesta (UDFJC), Magíster en Planeación Urbana y Regional (PUJ)

© 2026 Jonathan Tagua. El código y el diseño del mapa no se pueden copiar, modificar ni redistribuir sin permiso del autor. La información de las redes es de la EAAB.
