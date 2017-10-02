---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU043 - MODIFICAR TAREA

**Caso de Uso	**  Modificar Tarea CU043

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una tarea creada para el proceso ([CU042](cu042_crear_tarea))

*  Debe estar en la pestaña "diseñador" del editor de proceso

**Reglas de Negocio**

*  Los datos se actualizan en la tabla "tarea"

*  Se pueden modificar los siguientes datos de una tarea:
    * Nombre 
    * Si es inicial
    * Si es final
    * Tipo de asignación:
      * Cíclica (indica que a medida que la tarea esta operativa, es asignada a los miembros del grupo uno tras otro)
      * Manual (la asignación de la próxima tarea es consultada al finalizar la tarea actual)
      * Autoservicio (la asignación de la tarea en curso, es auto asignada por un usuario perteneciente al grupo de trabajo, esta asignación la realiza el usuario directamente desde su bandeja de entrada)
      * Usuario (Es asignada directamente a un usuario)
    * Usuario a quien se le asigna la tarea
    * Si debe notificar vía e-mail al usuario la asignación
    * Si se almacenará el usuario que realiza la tarea
    * Variable en que se almacenará el usuario
    * Eventos
    * Pasos
    * Eventos externos
    * Pasos de confirmación
    * Modo de acceso:
      * Grupos de usuarios (solo los usuarios que pertenezcan a un grupo especifico)
      * Público (cualquier persona podría acceder a la tarea sin siquiera haber puesto sus credenciales en el sitio)
      * Registrados (cualquier persona que esté registrado en el sitio)
      * ClaveUnica (cualquier persona que acceda a través del sistema de autenticación Clave Única)
    * Grupos de usuarios que pueden acceder a la tarea
    * Activación (si, no, por fecha)
    * Fecha de inicio de Activación
    * Fecha de fin de Activación
    * Si tiene vencimiento
    * Valor de vencimiento
    * Unidad de vencimiento ("days", "weeks", "months", "years")
    * Si solo se deben considera días hábiles para el vencimiento
    * Si se debe notificar cuando se acerque el vencimiento
    * Cuantos días antes del vencimiento se debe notificar
    * E-mail al que se debe notificar del vencimiento
    * Texto de previsualización
    * Si la tarea es externa y puede ejecutar servicios

**Post-condición**  Se modifica una tarea en el modelo del proceso

**Propósito	**  Modificar una tarea en el modelo del proceso

**Resumen	**  Permite modificar una tarea en el modelo del proceso

 | Paso                                                                                                                                                                                                                          | Acción del Actor                                            | Paso | Respuesta del Sistema                                                                                                        | 
 | ----                                                                                                                                                                                                                          | -----------------                                            | ---- | ---------------------                                                                                                        | 
 | 1.                                                                                                                                                                                                                            | Hace doble clic sobre una tarea                              | 2.   | Valida que el usuario tenga el mismo ID de cuenta que de la cuenta que tiene el proceso                                      | 
 |                                                                                                                                                                                                                               |                                                              | 3.   | Obtiene los datos de la tarea junto con los de formulario y acciones y los despliega en una ventana que permite modificarlos | 
 | 4.                                                                                                                                                                                                                            | Modifica los datos necesarios y presiona el botón "Guardar" | 5.   | Guarda los datos y cierra la ventana                                                                                         | 
 | Cursos alternativos                                                                                                                                                                                                      ||||
 | 4.1                                                                                                                                                                                                                           | Presiona el botón "Cerrar"                                  | 5.1  | No se realiza la modificación y se cierra la ventana                                                                        | 

