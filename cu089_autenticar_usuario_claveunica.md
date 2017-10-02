---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU089 - AUTENTICAR USUARIO CON CLAVE UNICA

**Caso de Uso	**  Autenticar Usuario con ClaveUnica CU089

**Actores	**  Usuario FrontEnd

**Referencias**  

*  /controllers/autenticacion.php

**Pre-condición** 

**Reglas de Negocio**

*  Las credenciales se validan en el sistema ClaveUnica

*  Si el usuario autenticado con ClaveUnica no existe en SIMPLE, se deben agregar los siguientes datos:
    * Nombre
    * Apellido Paterno
    * Apellido Materno
    * Correo Electrónico
    

**Post-condición**  Se guarda el ID de usuario en sesión y queda autenticado

**Propósito	**  Autenticar al usuario

**Resumen	**  Permite autenticar al usuario a través del Sistema ClaveUnica. ClaveUnica es una contraseña única para acceder a todos los servicios del Estado, de manera fácil y segura

