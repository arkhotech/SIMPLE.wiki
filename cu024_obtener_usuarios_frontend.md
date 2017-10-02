---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU024 - OBTENER USUARIOS FRONTEND

**Caso de Uso	**  Obtener Usuarios FrontEnd CU024

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

**Reglas de Negocio**

*  Los datos se obtienen desde la tabla "Usuario"

*  Se obtienen los siguientes datos del usuario:
    * Nombre de usuarios (username)
    * Nombres
    * Apellido paterno
    * Apellido materno
    * Grupos a los que pertenece
    * Si está disponible o no, de tal forma que no se le asignen tareas

**Post-condición**  Se muestran los usuarios que pueden acceder al sitio

**Propósito	**  Mostrar los usuarios que pueden acceder al sitio

**Resumen	**  Muestra los usuarios que pueden acceder al sitio

