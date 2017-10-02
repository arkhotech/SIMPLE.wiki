---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU035 - ELIMINAR USUARIO BACKEND

**Caso de Uso	**  Eliminar Usuario BackEnd CU035

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Usuarios BackEnd ([CU032](cu032_obtener_usuarios_backend))

**Reglas de Negocio**

*  Los datos del usuario se eliminan de la tabla "usuario_backend"

*  La eliminación se realiza de manera física en la base de datos

**Post-condición**  Se elimina un usuario que puede configurar el sitio

**Propósito	**  Eliminar un usuario que puede configurar el sitio

**Resumen	**  Se elimina un usuario y que puede configurar el sitio

