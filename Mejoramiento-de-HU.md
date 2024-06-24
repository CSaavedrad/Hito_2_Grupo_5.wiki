# Cambios en el código:
Como se menciono en los resultados de la inspección con sonarcloud se encontraron 3 errores menores que corregimos.
* El primer issue tiene que ver con la parte del código que genera un link para el contacto con el tallerista, lo que tiene que ver con la HU6. El cambio es simplemente quitar el f antes del string para que este no este intentando formatearse.
* El segundo issue es un error en los imports de la API, no tiene una HU específica ya que la API de cierta forma interactúa con todas las HU. El cambio es simplemente quitar el import sobrante.
* El tercer issue también se encuentra en la API pero específicamente en la parte que tiene que ver con la búsqueda de talleristas, esto se relaciona con la HU1, el error esta en que sobra un return que no tiene ningún uso. Se quitó ese return que sobraba.
# Reinspección:
Como se menciono corregimos los 3 issues relevantes que teníamos y el que no consideramos relevante, ya que se encuentra en código obsoleto, lo marcamos como aceptado. Al realizar la reinspección encontramos que no hay errores.

![Resumen2](https://raw.githubusercontent.com/CSaavedrad/Hito_2_Grupo_5/master/Codes/inspections/Segunda%20inspecci%C3%B3n/Resumen.JPG)