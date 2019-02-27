Existen dos maneras de controlar el tiempo de una consulta en SQL:
1. La conexión interna de la consulta a la base de datos
2. La conexión remota de la consulta a la base de datos (cuando se conecta a la BD desde un dispositivo diferente al original)

Para la primera opción los pasos para eliminar la restricción de tiempo de una consulta son:
 - Sobre la base de datos que se desea modificar, clic derecho y propiedades.
 - En la pestaña de "Connections" en la categoría "Remote server connections" en el campo de "Remote query connection" digitar el número de segundos después del que se cancelará la conexión de la consulta (Si se desea eliminar del todo la restricción digitar un (0) cero)

Para la segunda opción los pasos para ampliar el timeout es:
 - Sobre la base de datos que se desea modificar, clic derecho y propiedades.
 - En la pestaña de "Advanced" bajo la categoría "Network" modificar el campo "Remote Login Timeout" y digitar el número de segundos después del que se cancelará la conexión de la consulta.