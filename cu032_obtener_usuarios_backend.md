---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU032 - OBTENER USUARIOS BACKEND

**Caso de Uso	**  Obtener Usuarios BackEnd CU032

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

**Reglas de Negocio**

*  Los datos se obtienen desde la tabla "usuario_backend"

*  Se obtienen los siguientes datos del usuario:
    * E-mail
    * Nombres
    * Apellidos
    * Roles

**Post-condición**  Se muestran los usuarios que pueden configurar el sitio

**Propósito	**  Mostrar los usuarios que pueden configurar el sitio

**Resumen	**  Muestra los usuarios que pueden configurar el sitio

