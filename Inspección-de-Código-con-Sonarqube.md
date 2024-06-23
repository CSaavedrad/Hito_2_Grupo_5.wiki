# Resultados de inspección:
Al realizar la inspección con sonarcloud encontramos 4 quality issues todos pertinentes a la mantenibilidad de nuestro software, sonarcloud claisifca estos issues como 1 de alto impacto, 1 de impacto medio y 2 de impacto bajo, sin embargo el issue de alto impacto se encuentra en "Sistema-de-busqueda.py" que es un archivo que ya no estamos usando para el proyecto (fue cambiado por "Sistema-de-busqueda-POO.py") y sigue en el repositorio a modo de ver el versionamiento, este cambio se realizo a la hora de cambiar la lógica del código de Python a una de programación orientada a objetos pues se nos recomendó hacer eso el semestre pasado. Ya que este issue no se encuentra en el código con el que estamos trabajando no se considerara.

# Issues:

*Impacto Medio: Este issue consiste en el mal uso de formateo de string, estamos usando f"http://localhost:3000/generar_enlace" que es llamado como un formateo de string pero no se esta utilizando esta cualidad correctamente (Ya que no hay una variable siendo reemplazada con el uso de {}). Sonarcloud nos dice que esto puede generar errores pues al no estar formateado correctamente podría haber un error en el string generado y que esto tiene un impacto medio en nuestro proyecto. Nosotros no hemos tenido problema a la hora de usar el string por lo que no consideramos que tenga mayor impacto, sin embargo se cambiara para evitar confusiones futuras y lograr que el código esté más limpio.
*Impacto Bajo 1: Este issue consiste en un import a json que no esta siendo usado en el archivo app.js. Similar al anterior consideramos que no tiene mayor impacto en nuestro proyecto pero se removerá este import para mantener el código ordenado.
*Impacto Bajo 2: Este issue 

# Impacto en nuestro proyecto:
Como ya se mencionó el concern de interoperabilidad del sistema se tradujo en el uso de APIs.

La usabilidad fue uno de los puntos que en la presentación final del semestre pasado el cliente nos dijo que podríamos mejorar, sobretodo en el uso de notación json en la interfaz, se nos indicó que algunos integrantes de Apprende podrían encontrar esto confuso, considerando este feedback se tradujo lo que estaba en formato json a algo más legible en los resultados de búsqueda, también se considero esto a la hora de mostrar el historial.

Finalmente en cuanto al concern de seguridad no se han implementado formas de abordar esto, como mencionamos anteriormente se pensó en hacer un sistema de login, sin embargo también estamos evaluando la alternativa de implementar sistemas de terceros para implementar la seguridad.