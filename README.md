# Control FV · Gasolina

App de una sola página (`index.html`) para QiORA Conecta:

1. **Dashboard**: carga `CONSUMO GASOLINA 2026.xlsx` (hojas PRESUPUESTO, BITÁCORAS, CONSUMO X PLACA) y muestra consumo vs presupuesto, % de eficiencia por sucursal, dispersiones general/extra/asignación, consumo mensual por placa y precio del combustible.
2. **Presentaciones**: genera en PDF los resultados **semanales** y **mensuales** con el diseño de Control FV. Las láminas de gasolina salen del Excel; siniestros, taller, descuentos, GPS, acciones y láminas libres salen del archivo de captura (`Descargar plantilla de captura` dentro de la app).

Todo se procesa en el navegador: los archivos no se suben a ningún servidor y el repo no contiene datos.

Uso local: abrir `index.html` en Chrome. Publicado con GitHub Pages.
