---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU015 - AUTENTICAR USUARIO BACKEND

**Caso de Uso	**  Autenticar Usuario BackEnd CU015

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

**Reglas de Negocio**

*  Las credenciales se validan en la tabla "usuario_backend"

*  Dependiendo de el o los roles que tenga el usuario autenticado, se le mostrarán los items del menús superior, tal como se indica en el siguiente recuadro:

 | ::: ^^  Menú Superior  ^^^^^^                           |              
 | ------------------------------                           |              
 | :::                                                      |               | Agenda | Modelador de Proceso | Seguimiento | Gestión | Auditoria | API | Configuración | 
 | Roles  |super|  X  |  X  |  X  |  X  |  X  |  X  |  X  |
 | :::                                                      | modelamiento  |        | X                    |             |          |           |     |                | 
 | :::                                                      | seguimiento   |        |                      | X           |          |           |     |                | 
 | :::                                                      | operacion     |        |                      | X           |          |           |     |                | 
 | :::                                                      | gestion       |        |                      |             | X        |           |     |                | 
 | :::                                                      | reportes      |        |                      |             | X        |           |     |                | 
 | :::                                                      | desarrollo    |        |                      |             |          |           | X   |                | 
 | :::                                                      | configuracion |        |                      |             |          |           |     |                | 
 | :::                                                      | agenda        | X      |                      |             |          |           |     |                | 


**Post-condición**  Se guarda el ID de usuario en sesión y queda autenticado

**Propósito	**  Autenticar al usuario

**Resumen	**  El actor ingresa su usuario y contraseña para autenticarse

