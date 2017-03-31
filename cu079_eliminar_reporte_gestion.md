---
layout: liquibase
lang: en
---
    CASO DE USO CU079 - ELIMINAR REPORTE DE GESTION

**Caso de Uso	**  Eliminar Reporte de Gestión CU079

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "reportes" y/o "super"

*  Debe existir al menos un reporte creado para la Cuenta ([CU076](app/simple/cu077_crear_reporte_gestion))

*  Se debe ejecutar el caso de uso Obtener Reportes([CU075](app/simple/cu076_obtener_reportes_gestion))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "reporte"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea eliminar el reporte

*  El usuario debe tener asignado el proceso para el cual se quiere eliminar el reporte

*  La eliminación se realiza de forma física en la base de datos

**Post-condición**  Se elimina un reporte del proceso

**Propósito	**  Eliminar un reporte del proceso

**Resumen	**  Permite eliminar un reporte del proceso

