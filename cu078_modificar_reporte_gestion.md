---
layout: liquibase
lang: en
---
    CASO DE USO CU078 - MODIFICAR REPORTE DE GESTION

**Caso de Uso	**  Modificar Reporte de Gestión CU078

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "reportes" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Reportes de Gestión ([CU075](app/simple/cu076_obtener_reportes_gestion))

**Reglas de Negocio**

*  Los datos se modifican de la tabla "reporte"

*  Permite modificar los datos de un reporte, según las reglas especificadas en el caso de uso Crear Reporte ([CU076](app/simple/cu077_crear_reporte_gestion))

*  El usuario debe ser de la misma cuenta que el proceso del cual se desea modificar el reporte

*  El usuario debe tener asignado el proceso para el cual se quiere modificar el reporte

**Post-condición**  Se modifican los datos de un reporte del proceso

**Propósito	**  Modificar los datos de un reporte del proceso

**Resumen	**  Permite modificar los datos de un reporte del proceso

