

| Caso de Prueba| INPUT | OUTPUT Esperado  | Contexto de ejecución | endpoint| método | HU involucrada | 
|---------------|-------|------------------|-----------------------|---------|--------|----------------|
| get_history   || Lista de talleristas en el historial | Cuando un organizador solicite ver la lista de talleristas actual, se debe retornar la lista sin errores| '/historial'|GET| HU3 y HU4, se involucra el almacenamiento de talleristas elegidos en búsquedas pasadas|
|get_history_blank| | "El historial esta vacío" | Se espera que si un organizador solicita ver la lista actual de talleristas, cuando la base de datos del historial esta vacía, el sistema notifique esta situación| '/historial'| GET| HU3 y HU4, se involucra el almacenamiento de talleristas elegidos en búsquedas pasadas|
|post_busqueda_notem| "taller" | "ChatGPT encontró la temática del taller." | Se espera que si un organizador ingresa una descripción de taller de la que no se pueda interpretar una temática, el sistema devuelva una respuesta sobre tal hecho. | '/busqueda'| POST | H1, se involucra la búsqueda de talleristas|
|post_busqueda| "taller de yoga" | Lista de talleristas relacionados con la temática "yoga" | Se espera que si un organizador ingresa una descripción de taller con una temática interpretable, el sistema devuelva una lista de diccionarios con talleristas relacionados con dicha temática. | '/busqueda'| POST | H1, se involucra la búsqueda de talleristas|
