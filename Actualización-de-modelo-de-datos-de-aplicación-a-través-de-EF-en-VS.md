20190808
# ¡¡¡¡IMPORTANTE!!!!

La aplicación PLATAFORMA SIP (Solución PROYECTO5) hace uso de EF en VS para importar como modelo de datos las distintas entidades de la base de datos CONTRATISTAS que vayan a ser usadas en como modelos u objetos en la aplicación. Por esta razón cualquier cambio que se desee hacer que implique hacer uso de nuevas entidades creadas en la base de datos o que implique modificaciones sobre entidades de a base de datos que son usadas en la aplicación, requerirá una actualización del modelo de datos contratistas.edmx.

Por esta razón y debido a que habrá modelos generados a partir de entidades vistas de la base de datos, hay que tener en cuenta que las llaves primarias que se detectan al importar el modelo no siempre son las necesarias por tanto hay que verificar los siguientes puntos:

1. VISTA_DETALLES_REVISIONES: Usualmente cuando se carga o se actualiza la entidad VISTA_DETALLES_REVISIONES del modelo de datos, VS y EF identifican por defecto el campo COD_PROYECTO como la llave primaria de esta entidad.

```diff
- Esto ocasiona problemas en la grid padre de la vista Calificaciones/Index en la tab Revisar
```
Esta grid padre se pega de la vista VISTA_DETALLES_REVISIONES de la base de datos donde se observa que esta vsita tiene las agrupaciones proyecto-año-mes de manera correcta. Sin embargo, cuando la llave primaria del modelo de datos es COD_PROYECTO el agrupamiento de las calificaciones a revisar no se ve de manera correcta (en la grid padre trae una revisión varias veces cuando debiera traer las distintas agrupaciones de proyecto-mes-año). 

```diff
+ Por esta razón es necesario modificar esto manualmente el modelo de datos en contratistas.edmx y verificar que el modelo de la entidad VISTA_DETALLES_REVISIONES tenga como llave primaria únicamente el campo COD_VISTA_DETALLES_REVISIONES y no COD_PROYECTO.
```

