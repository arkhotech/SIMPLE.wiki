---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU027 - ELIMINAR USUARIO FRONTEND

**Caso de Uso	**  Eliminar Usuario FrontEnd CU027

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Usuarios ([CU024](cu024_obtener_usuarios_frontend))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "usuario"

*  Se elimina el usuario de la tabla "grupo_usuarios_has_usuario"

*  El usuario backend (actor) debe pertenecer a la misma cuenta del usuario que se desea eliminar

*  No se puede eliminar un usuario que participe en tramites existentes

*  La eliminación se realiza de manera física en la base de datos

**Post-condición**  Se modifican los datos de un usuario

**Propósito	**  Modificar los datos de un usuario

**Resumen	**  Se modifican los datos de un usuario

 | Paso                                                                                                                                                                                  | Acción del Actor                                               | Paso | Respuesta del Sistema                                                              | 
 | ----                                                                                                                                                                                  | -----------------                                               | ---- | ---------------------                                                              | 
 | 1.                                                                                                                                                                                    | Presiona el botón "Eliminar" del usuario que se desea eliminar | 2.   | Despliega una ventana de confirmación de la acción                               | 
 | 3.                                                                                                                                                                                    | Presiona el botón "Aceptar"                                    | 4.   | Valida que el usuario backend pertenezca a la misma cuenta que el usuario          | 
 |                                                                                                                                                                                       |                                                                 | 5.   | Se elimina el usuario de la base de datos                                          | 
 | Cursos alternativos                                                                                                                                                              ||||
 | 3.1                                                                                                                                                                                   | Presiona el botón "Cancelar"                                   | 4.1  | Se cierra la ventana de confirmación                                              | 
 |                                                                                                                                                                                       |                                                                 | 4.2  | Si no se cumple con la validación, se despliega el mensaje explicativo al usuario | 

