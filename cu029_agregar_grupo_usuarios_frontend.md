---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU029 - AGREGAR GRUPO DE USUARIO FRONTEND

**Caso de Uso	**  Agregar Grupo de Usuario FrontEnd CU029

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Grupos de Usuarios ([CU028]( cu028_obtener_grupos_usuarios_frontend))

**Reglas de Negocio**

*  Los datos del grupo se ingresan en la tabla "grupo_usuarios"

*  Los usuarios que pertenecen al grupo se ingresan en la tabla "grupo_usuarios_has_usuario"

*  El grupo es asignado a la cuenta actual

*  Se pueden ingresar los siguientes datos:
    * Nombre (obligatorio)
    * Usuarios que pertenecen al grupo

**Post-condición**  Se crea un grupo de usuario

**Propósito	**  Crear un grupo de usuario

**Resumen	**  Se crea un grupo de usuario y queda asociada a la cuenta actual

 | Paso                                                                                                                                                                                        | Acción del Actor                                | Paso | Respuesta del Sistema                                                                                   | 
 | ----                                                                                                                                                                                        | -----------------                                | ---- | ---------------------                                                                                   | 
 | 1.                                                                                                                                                                                          | Presiona el botón "Nuevo"                       | 2.   | Despliega un formulario que permite ingresar los datos de un grupo de usuarios                          | 
 | 3.                                                                                                                                                                                          | Ingresa los datos y presiona el botón "Guardar" | 4.   | Valida que se ingresen los campos obligatorios                                                          | 
 |                                                                                                                                                                                             |                                                  | 5.   | Se guardan los datos en base de datos y se redirecciona a la página que muestra los grupos de usuarios | 
 | Cursos alternativos                                                                                                                                                                    ||||
 | 4.1                                                                                                                                                                                         | Presiona el botón "Cancelar"                    | 4.1  | Redirecciona la página que muestra los grupos de usuarios                                              | 
 |                                                                                                                                                                                             |                                                  | 4.2  | Si no se cumple con alguna de las validaciones indicadas, se despliega un mensaje explicativo           | 

