Cuando se crea una doble lista de precios en el software de presupuestos, genera inconvenientes ya que al generar un presupuesto se escoge el precio de la última BBDD, sin importar que se escoja cualquiera de las dos.
Por lo tanto, para evitar inconvenientes en la generación de los presupuestos y los precios del mismo, se deberá eliminar de las siguientes tablas, todas las fechas duplicadas:
- PrecioInsumo
- PrecioApu
- FechasActualizaPrecio
- CambioPrecioInsumo