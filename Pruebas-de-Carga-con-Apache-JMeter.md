# Plan de Pruebas
Se diseñó un plan de pruebas que cuente con 99 usuarios. El periodo de lanzamiento de los usuarios se fue bajando desde 10 segundos hasta alcanzar alguno que comience a dar problemas en el sistema. De modo que el resultado fue un periodo de 3 segundo con dos ejecuciones por usuario. 
![Grupo de Usuarios](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/3e3f548b-304e-4bb9-ab22-bd6e2782a96a)

Considerando este formato se consideraron 3 pruebas correspondientes a 3 endpoints importantes en nuestra aplicación: 
- Búsqueda de Taller
![Prueba Búsqueda](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/e21434fd-d616-4d97-ba8a-fe965f7f9935)

- Mostrar Historial
![Prueba Historial](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/c2ea0fad-bb2f-426c-bbde-264cd6b43a10)

- Marcar válido a un tallerista
![Prueba Marcar_valido](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/3b21d0cd-33ee-46d5-9422-7d9ef363854f)

NOTA: "LINK_CONTACTO" hace referencia a que se tiene que rellenar el espacio de la descripción JSON con el link de un contacto de tallerista que se encuentre en el historial para hacer efectiva la prueba, dado que el historial se encontraba vacío y que no se ejecutó esta prueba, decidimos dejar el parámetro de esa forma.

A continuación se ejecutó la prueba de Búsqueda, mostrando los siguientes resultados:
- Árbol de resultados:
![Árbol de Resultados de Búsqueda correcta](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/9d20a605-c762-49ad-9770-e88f69dd54db)
![Árbol de Resultados de Búsqueda incorrecta](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/c0c3a9cf-4383-4b6d-b4ef-7eef4dadc4e8)
- Gráfico de Resultados
![Gráfico de Resultados de Búsqueda](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/6fd1cd58-a271-4699-a71a-15a1215ea5a8)
- Gráfico Response Time
![Gráfico Response Time de Búsqueda](https://github.com/CSaavedrad/Hito_2_Grupo_5/assets/128843340/3dc6b5ed-77e9-48e9-a024-edd4dfdaab3e)


# Resultado de pruebas 
Consideramos que para el alcance del proyecto, las pruebas se comportaron de muy buena forma ya que se rechazaron muy pocas búsquedas pese a se realizo una prueba de carga sobredimensionada para el Sistema de búsqueda de APPRENDE, dado que es una pyme y que el proyecto es una aplicación interna de la empresa. Igualmente se simularon 99 instancias entre búsquedas, revisiones de historial y validación de contacto en 3 segundos, pero también hay que considerar que en general tiene un pobre desempeño en tiempos de respuesta con casos de 13 segundos. 
Este desempeño se puede deber al tiempo de respuesta que presenta OpenAI, dado que habrían 99 usuarios consultando una búsqueda en un corto periodo de tiempo, el sistema de prompts puede llegar a saturarse y aumentar en tiempo. 

# Conclusión
El proyecto demostró capacidad suficiente para APPRENDE al soportar una buena carga de solicitudes en un corto periodo de tiempo, pero con una gran demora en su respuesta, esto tiene que ver con un trade off entre la automatización de resultados y el tiempo de respuesta, ya que al automatizar la búsqueda estamos dependiendo de ChatGPT y de un webscrapper los cúales son los principales culpables de la demora. Consideramos que para el cliente es más importante la facilidad de uso de la aplicación que el tiempo de respuesta, aún así podrían hacerse esfuerzos de disminuir esta demora.