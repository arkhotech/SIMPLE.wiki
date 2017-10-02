---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU093 - MODIFICAR INFORMACION DE LA CUENTA

**Caso de Uso	**  Modificar Información de la Cuenta CU093

**Actores	**  Usuario FrontEnd

**Referencias**  

*  /controllers/autenticacion.php

**Pre-condición** 

*  El actor debe estar autenticado a través del formulario de SIMPLE ([CU088](cu088_autenticar_usuario_simple))

**Reglas de Negocio**

*  Los datos se modifican en la tabla "usuario"

*  Se pueden modificar los siguientes datos:
    * Nombres
    * Apellido Paterno
    * Apellido Materno
    * Correo electrónico
    * Y si estas disponible o no

**Post-condición**  Se modifican los datos del usuario del módulo FrontEnd de SIMPLE

**Propósito	**  Modificar los datos del usuario del módulo FrontEnd de SIMPLE

**Resumen	**  Se modifica los datos del usuario del módulo FrontEnd de SIMPLE

