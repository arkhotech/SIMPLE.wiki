---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU026 - MODIFICAR USUARIO FRONTEND

**Caso de Uso	**  Modificar Usuario FrontEnd CU026

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Usuarios ([CU024](cu024_obtener_usuarios_frontend))

**Reglas de Negocio**

*  Los datos del usuario se modifican en la tabla "Usuario"

*  Los grupos a los que pertenece el usuario se guarda en la tabla "UsuarioGrupo"

*  El usuario backend (actor) debe pertenecer a la misma cuenta del usuario que se desea actualizar

*  Se pueden modificar los siguientes datos de usuario:
    * Contraseña (debe tener como mínimo 6 caracteres)
    * Nombres
    * Apellido paterno
    * Apellido materno
    * Correo electrónico
    * Si está disponible
    * Grupos a los que pertenece

**Post-condición**  Se modifican los datos de un usuario

**Propósito	**  Modificar los datos de un usuario

**Resumen	**  Se modifican los datos de un usuario

 | Paso                                                                                                                                                                                                                                                                                                      | Acción del Actor                                              | Paso | Respuesta del Sistema                                                                                                                                                                                    | 
 | ----                                                                                                                                                                                                                                                                                                      | -----------------                                              | ---- | ---------------------                                                                                                                                                                                    | 
 | 1.                                                                                                                                                                                                                                                                                                        | Presiona el botón "Editar" del usuario que se desea modificar | 2.   | Despliega un formulario que permite modificar los datos de un usuario                                                                                                                                    | 
 | 3.                                                                                                                                                                                                                                                                                                        | Modifica los datos y presiona el botón "Guardar"              | 4.   | Valida que se ingresen los campos obligatorios, que los datos sean válidos, que el correo electrónico no existan en base de datos y que el usuario backend pertenezca a la misma cuenta que el usuario | 
 |                                                                                                                                                                                                                                                                                                           |                                                                | 5.   | Se guardan los datos en base de datos y se redirecciona a la página que muestra los usuarios                                                                                                            | 
 | Cursos alternativos                                                                                                                                                                                                                                                                                  ||||
 | 3.1                                                                                                                                                                                                                                                                                                       | Presiona el botón "Cancelar"                                  | 4.1  | Redirecciona la página que muestra los usuarios                                                                                                                                                         | 
 |                                                                                                                                                                                                                                                                                                           |                                                                | 4.2  | Si no se cumple con alguna de las validaciones indicadas, el usuario despliega el mensaje explicativo                                                                                                    | 

