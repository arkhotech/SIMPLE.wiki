---
layout: liquibase
lang: en
---
    CASO DE USO CU039 - ELIMINAR PROCESO

**Caso de Uso	**  Eliminar Proceso CU039

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos un proceso ([CU037](app/simple/cu037_crear_proceso))

*  Se debe ejecutar el caso de uso Obtener Procesos ([CU036](app/simple/cu036_obtener_procesos))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "proceso"

*  El usuario debe ser de la misma cuenta, que el proceso que se desea eliminar

*  La eliminación es física en la base de datos

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación “Eliminación de Proceso”

**Post-condición**  Se elimina un proceso del la cuenta

**Propósito	**  Eliminar un proceso de la cuenta

**Resumen	**  Permite eliminar un proceso de la cuenta

