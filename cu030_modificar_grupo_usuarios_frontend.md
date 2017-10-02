---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU030 - MODIFICAR GRUPO DE USUARIOS FRONTEND

**Caso de Uso	**  Modificar Grupo de Usuarios FrontEnd CU030

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Grupos de Usuarios ([CU028](cu028_obtener_grupos_usuarios_frontend))

**Reglas de Negocio**

*  Los datos del grupo se modifican en la tabla "grupo_usuarios"

*  Los usuarios que pertenecen al grupo se ingresan en la tabla "grupo_usuarios_has_usuario"

*  El usuario backend (actor) debe pertenecer a la misma cuenta que pertenece el grupo que se desea actualizar

*  Se pueden modificar los siguientes datos del grupo:
    * Nombre del grupo
    * Usuarios que pertenecen al grupo

**Post-condición**  Se modifican los datos de un usuario

**Propósito	**  Modificar los datos de un usuario

**Resumen	**  Se modifican los datos de un usuario, tales como, el nombre y/o los usuarios que pertenecen a el

 | Paso                                                                                                                                                                                                                  | Acción del Actor                                                        | Paso | Respuesta del Sistema                                                                                    | 
 | ----                                                                                                                                                                                                                  | -----------------                                                        | ---- | ---------------------                                                                                    | 
 | 1.                                                                                                                                                                                                                    | Presiona el botón "Editar" del grupo de usuarios que se desea modificar | 2.   | Despliega un formulario que permite modificar los datos del grupo de usuarios                            | 
 | 3.                                                                                                                                                                                                                    | Modifica los datos y presiona el botón "Guardar"                        | 4.   | Valida que se ingresen los campos obligatorios                                                           | 
 |                                                                                                                                                                                                                       |                                                                          | 5.   | Se guardan los datos y se redirecciona a la página que muestra los grupos de usuarios                   | 
 | Cursos alternativos                                                                                                                                                                                              ||||
 | 3.1                                                                                                                                                                                                                   | Presiona el botón "Cancelar"                                            | 4.1  | Redirecciona la página que muestra los grupos de usuarios                                               | 
 |                                                                                                                                                                                                                       |                                                                          | 4.2  | Si no se cumple con alguna de las validaciones indicadas, se despliega el mensaje explicativo al usuario | 

