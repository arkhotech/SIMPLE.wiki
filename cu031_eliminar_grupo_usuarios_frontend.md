---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU031 - ELIMINA GRUPO DE USUARIO FRONTEND

**Caso de Uso	**  Eliminar Grupo de Usuario FrontEnd CU031

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Grupos de Usuarios ([CU028]( cu028_obtener_grupos_usuarios_frontend))

**Reglas de Negocio**

*  El usuario backend (actor) debe pertenecer a la misma cuenta que pertenece el grupo que se desea eliminar

*  La eliminación se realiza de manera física en la base de datos

*  Los datos se eliminan de la tabla “grupo_usuarios”

*  Se elimina el grupo de la tabla “grupo_usuarios_has_usuario”

**Post-condición**  Se elimina un grupo de usuarios

**Propósito	**  Eliminar un grupo de usuarios

**Resumen	**  Se elimina un grupo de usuarios

