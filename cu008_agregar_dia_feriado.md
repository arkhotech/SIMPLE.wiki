---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU008 - AGREGAR DIA FERIADO

**Caso de Uso	**  Agregar Día Feriado CU008

**Actores	**  Usuario Manager

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado (CU001)

*  Se deben obtener los días feriados previamente (CU007)

**Reglas de Negocio**

**Post-condición**  Se agrega un día feriado a la agenda

**Propósito	**  Agregar un día feriado a la agenda

**Resumen	**  

 | Paso                      | Acción del Actor                                                  | Paso | Respuesta del Sistema  |                                                                                                     
 | ----                      | -----------------                                                  | ---- | ------------------------                                                                                                     
 | 1.                        | Selecciona el día del calendario que se desea marcar como feriado | 2.   | Despliega una ventana modal con un formulario que permite ingresar el detalle del feriado                                     | 
 | 3.                        | Ingresa el detalle del feriado y presiona el botón "Agregar"      | 4.   | Valida que ese día no esté marcado como feriado. Luego, se envía un request POST al servicio de agenda, método "daysOff". | 
 |                           |                                                                    | 5.   | Si el servicio de agenda devuelve un código exitoso (200 o 201), se recarga la página de feriados                           | 
 | Cursos alternativos  ||||
 | 3.1                       | No se ingresa el detalle y se presiona el botón "Agregar"         | 4.1  | Despliega un mensaje indicando que falta agregar el detalle                                                                   | 
 |                           |                                                                    | 5.1  | Si el servicio de agenda devuelve el código 1080, se envía al usuario que ese feriado ya existe en la agenda                | 
 |                           |                                                                    | 5.2  | Si ocurre cualquier error en el proceso, se captura el error y se envía un mensaje al usuario                                | 

