---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU044 - ELIMINAR TAREA

**Caso de Uso	**  Eliminar Tarea CU044

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una tarea creada para el proceso ([CU042](cu042_crear_tarea))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "tarea"

*  La eliminación se realiza de forma física en la base de datos

*  Se guarda un registro en la tabla "auditoria_operaciones", con la operación "Eliminación de Tarea"

**Post-condición**  Se elimina una tarea en el modelo del proceso

**Propósito	**  Eliminar una tarea en el modelo del proceso

**Resumen	**  Permite eliminar una tarea en el modelo del proceso

 | Paso                      | Acción del Actor               | Paso | Respuesta del Sistema  |                                                                                                                                                   
 | ----                      | -----------------               | ---- | ------------------------                                                                                                                                                   
 | 1.                        | Hace doble clic sobre una tarea | 2.   | Valida que el usuario tenga el mismo ID de cuenta que de la cuenta que tiene el proceso                                                                                     | 
 |                           |                                 | 3.   | Obtiene los datos de la tarea junto con los de formulario y acciones y los despliega en una ventana que permite modificarlos                                                | 
 | 4.                        | Presiona el botón "Eliminar"   | 5.   | Despliega un mensaje de confirmación de la eliminación                                                                                                                    | 
 | 6.                        | Presiona el botón "Aceptar"    | 7.   | Guarda un registro de auditoría de la eliminación de la tarea, elimina la tarea de la base de datos y cierra la ventana                                                   | 
 | Cursos alternativos  ||||
 |                           |                                 | 2.1  | Si el usuario tiene distinto ID de cuenta que la cuenta que contiene el proceso del cual se desea eliminar la tarea, el sistema despliega un mensaje explicativo al usuario | 
 | 6.1                       | Presiona el botón "Cancelar"   | 7.1  | No se realiza la eliminación y continua mostrando la ventana con los datos de la tarea                                                                                     | 

