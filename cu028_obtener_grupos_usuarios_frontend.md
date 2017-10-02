---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU028 - OBTENER GRUPOS DE USUARIOS FRONTEND

**Caso de Uso	**  Obtener Grupos de Usuarios FrontEnd CU028

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

**Reglas de Negocio**

*  Los datos se obtienen desde la tabla "GrupoUsuarios"

*  Se obtienen los siguientes datos del grupo:
    * Identificador
    * Nombre
    * Usuarios que pertenecen al grupo

**Post-condición**  Se muestran los grupos de usuarios que utiliza el sitio

**Propósito	**  Mostrar los grupos de usuarios que utiliza el sitio

**Resumen	**  Muestra los grupos de usuarios que utiliza el sitio

