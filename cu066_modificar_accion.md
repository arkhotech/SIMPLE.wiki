---
layout: liquibase
lang: en
---
    CASO DE USO CU066 - MODIFICAR ACCION

**Caso de Uso	**  Modificar Acción CU066

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una acción creada para el proceso ([CU065](app/simple/cu065_crear_accion))

*  Se debe ejecutar el caso de uso Obtener Acciones ([CU064](app/simple/cu064_obtener_acciones))

**Reglas de Negocio**

*  Los datos se actualizan en la tabla "accion"

*  El usuario debe ser de la misma cuenta que el proceso del cual se desea modificar la acción

*  Permite modificar los datos de una acción, según las reglas especificadas en el caso de uso Crear Acción ([CU065](app/simple/cu065_crear_accion))

**Post-condición**  Se modifican los datos de una acción del proceso

**Propósito	**  Modificar los datos de una acción  del proceso

**Resumen	**  Permite modificar los datos de una acción del proceso

