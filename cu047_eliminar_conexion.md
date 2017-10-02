---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU047 - ELIMINAR CONEXION

**Caso de Uso	**  Eliminar Conexión CU047

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una conexión creada para el proceso ([CU045](cu045_crear_conexion))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "conexion"

*  La eliminación se realiza de forma física en la base de datos

**Post-condición**  Se elimina una conexión el modelo del proceso

**Propósito	**  Eliminar una conexión en el modelo del proceso

**Resumen	**  Permite eliminar una conexión en el modelo del proceso

 | Paso                                                                                                                                                                                                                                               | Acción del Actor                  | Paso | Respuesta del Sistema                                                                                                                                                       | 
 | ----                                                                                                                                                                                                                                               | -----------------                  | ---- | ---------------------                                                                                                                                                       | 
 | 1.                                                                                                                                                                                                                                                 | Hace doble clic sobre la conexión | 2.   | Valida que el usuario tenga el mismo ID de cuenta que de la cuenta que tiene el proceso                                                                                     | 
 |                                                                                                                                                                                                                                                    |                                    | 3.   | Obtiene los datos de la conexión y los despliega en una ventana que permite modificarlos                                                                                   | 
 | 4.                                                                                                                                                                                                                                                 | Presiona el botón "Eliminar"      | 5.   | Despliega un mensaje de confirmación de la eliminación                                                                                                                    | 
 | 6.                                                                                                                                                                                                                                                 | Presiona el botón "Aceptar"       | 7.   | Elimina la conexión de la base de datos y cierra la ventana                                                                                                                | 
 | Cursos alternativos                                                                                                                                                                                                                           ||||
 |                                                                                                                                                                                                                                                    |                                    | 2.1  | Si el usuario tiene distinto ID de cuenta que la cuenta que contiene el proceso del cual se desea eliminar la tarea, el sistema despliega un mensaje explicativo al usuario | 
 | 6.1                                                                                                                                                                                                                                                | Presiona el botón "Cancelar"      | 7.1  | No se realiza la eliminación y continua mostrando la ventana con los datos de la conexión                                                                                 | 

