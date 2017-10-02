---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU009 - ELIMINAR DIA FERIADO

**Caso de Uso	**  Eliminar Día Feriado CU009

**Actores	**  Usuario Manager

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado (CU001)

*  Se deben obtener los días feriados previamente (CU007)

**Reglas de Negocio**

*  Si un día se marca como feriado, no se eliminan sus citas, si es que tuviese alguna

**Post-condición**  Se elimina un día feriado a la agenda

**Propósito	**  Eliminar un día feriado a la agenda

**Resumen	**  Se elimina un día feriado a la agenda

 | Paso                      | Acción del Actor                                                                             | Paso | Respuesta del Sistema  |                                                                      
 | ----                      | -----------------                                                                             | ---- | ------------------------                                                                      
 | 1.                        | Selecciona el día feriado a eliminar de la lista de feriados y presiona el botón "Eliminar" | 2.   | Muestra un mensaje de confirmación de la acción                                              | 
 | 3.                        | Presiona el botón "Eliminar día"                                                            | 4.   | Envía una petición DELETE al servicio de agenda, método “daysOff” con el id del día \\ | 
 |                           |                                                                                               | 5.   | Se recarga la página de feriados                                                              | 
 | Cursos alternativos  ||||
 | 3.1                       | Se presiona el botón "Cerrar"                                                                | 4.1  | Se cierra la ventana modal                                                                     | 
 |                           |                                                                                               | 5.1  | Si ocurre cualquier error en el proceso, se captura el error y se envía un mensaje al usuario | 

