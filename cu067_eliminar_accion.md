---
layout: liquibase
lang: en
---
    CASO DE USO CU066 - ELIMINAR ACCION

**Caso de Uso	**  Eliminar Acción CU067

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una acción creada para el proceso ([CU065](app/simple/cu065_crear_accion))

*  Se debe ejecutar el caso de uso Obtener Acciones ([CU064](app/simple/cu064_obtener_acciones))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "accion"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea eliminar la acción

*  La eliminación se realiza de forma física en la base de datos

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación “Eliminación de Acción”

**Post-condición**  Se elimina una acción del proceso

**Propósito	**  Eliminar una acción del proceso

**Resumen	**  Permite eliminar una acción del proceso

 | Paso                                                                                                                                                                                                                                                 | Acción del Actor                                                     | Paso | Respuesta del Sistema                                                                                                                                | 
 | ----                                                                                                                                                                                                                                                 | -----------------                                                     | ---- | ---------------------                                                                                                                                | 
 | 1.                                                                                                                                                                                                                                                   | Presiona el botón “Eliminar” de la acción que se desea eliminar | 2.   | Despliega un mensaje de confirmación de la eliminación                                                                                             | 
 | 4.                                                                                                                                                                                                                                                   | Presiona el botón “Aceptar”                                      | 3.   | Valida que el usuario tenga permisos para eliminar una acción en el proceso actual                                                                  | 
 |                                                                                                                                                                                                                                                      |                                                                       | 5.   | Guarda un registro de auditoría de la eliminación de la acción. Elimina la acción de la base de datos y recarga la página de listar acciones \\ | 
 | Cursos alternativos                                                                                                                                                                                                                             ||||
 |                                                                                                                                                                                                                                                      |                                                                       | 2.1  | Si el usuario tiene distinto ID de cuenta que el proceso, se retorna un mensaje explicativo al usuario                                               | 
 | 4.1                                                                                                                                                                                                                                                  | Presiona el botón “Cancelar”                                     | 5.1  | No se realiza la eliminación y continua mostrando la ventana con las acciones                                                                       | 

