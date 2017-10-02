---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU077 - CREAR REPORTE DE GESTION

**Caso de Uso	**  Crear Reporte de Gestión CU077

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "reportes", y/o "super"

*  Se debe ejecutar el caso de uso Obtener Reportes de Gestión ([CU075](cu076_obtener_reportes_gestion))

**Reglas de Negocio**

*  Los datos se insertan en la tabla "reporte"

*  Un Reporte pertenece a un Proceso

*  Un Reporte tiene uno o mas Campos

*  Un reporte necesita los siguientes datos:
    * Nombre
    * Campos: Recibe los datos que usará el reporte en formato JSON

**Post-condición**  Se crea un reporte para gestionar un proceso de la cuenta

**Propósito	**  Crear un reporte para gestionar un proceso de la cuenta

**Resumen	**  Permite crear un reporte para gestionar un proceso de la cuenta

