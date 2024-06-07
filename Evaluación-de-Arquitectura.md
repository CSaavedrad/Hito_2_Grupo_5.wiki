# Concerns:
* Un concern que el cliente ha expresado reiteradamente es que los integrantes de Apprende que no son informáticos tienen que ser capaces de usar y entender la plataforma con facilidad, esto corresponde a un concern que impacta en el atributo de usabilidad.

* Otro requisito planteado por el cliente tiene que ver con la posibilidad de integrar la plataforma con otros sistemas a medida que Apprende crece y crea otras formas de gestionar talleres, esto se refleja en el uso de APIs para el desarrollo de nuestro sistema. Esto tiene que ver con la interoperabilidad de la arquitectura.

* Como tercer concern tenemos la importancia que le da el cliente a que terceros no puedan entrar a partes de la página a las que no están autorizados, esto esta sobretodo enfocado a que a la hora de contactarse con talleristas para que suban su propuesta de taller estos no puedan modificar partes sensibles de la página. Este concern afecta al atributo de seguridad.

# Trade Offs
Podemos identificar varios trade off entre estos concerns, el más obvio es que aumentar la seguridad requiere en la mayoría de los casos hacer que la página sea más compleja de usar, por ejemplo si se elige implementar un login es necesario además implementar una forma de hacer estas cuentas de forma que no cualquier persona pueda hacerse una y un sistema de recuperar contraseñas, etc... estos sistemas harán más compleja la plataforma y además será más difícil de usar al tener que recordar una contraseña, lo cual afecta al atributo de usabilidad.
# Impacto en nuestro proyecto:
Como ya se mencionó el concern de interoperabilidad del sistema se tradujo en el uso de APIs.

La usabilidad fue uno de los puntos que en la presentación final del semestre pasado el cliente nos dijo que podríamos mejorar, sobretodo en el uso de notación json en la interfaz, se nos indicó que algunos integrantes de Apprende podrían encontrar esto confuso, considerando este feedback se tradujo lo que estaba en formato json a algo más legible en los resultados de búsqueda, también se considero esto a la hora de mostrar el historial.

Finalmente en cuanto al concern de seguridad no se han implementado formas de abordar esto, como mencionamos anteriormente se pensó en hacer un sistema de login, sin embargo también estamos evaluando la alternativa de implementar sistemas de terceros para implementar la seguridad.