---
layout: liquibase
lang: en
---
    CASO DE USO CU082 - DESCARGAR PDF REPORTE DE GESTION

**Caso de Uso	**   Descargar PDF Reporte de Gestión CU082

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "reportes", "gestion" y/o "super"

*  Debe existir al menos un reporte creado para la Cuenta ([CU076](app/simple/cu077_crear_reporte_gestion))

*  Se debe ejecutar el caso de uso Obtener Reportes ([CU075](app/simple/cu076_obtener_reportes_gestion))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "reporte"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea obtener el reporte

*  El usuario debe tener asignado el proceso para el cual se quiere obtener el reporte

**Post-condición**  Se descarga en formato PDF un reporte de la Cuenta

**Propósito	**  Descargar en formato PDF un reporte de la Cuenta

**Resumen	**  Permite descargar en formato PDF un reporte de la Cuenta

