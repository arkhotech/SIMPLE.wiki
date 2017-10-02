---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU076 - OBTENER REPORTES DE GESTION

**Caso de Uso	**  Obtener Reportes de Gestión CU076

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "gestion" y/o "super"

*  Se muestran los siguientes datos de cada reporte
    * Nombre
    * Filtros, se utilizan para acotar la información al generar el reporte
      * Fecha Inicio
      * Fecha Fin
    * Acciones
      * Ver
      * Descargar Excel
      * Descargar PDF
      * Editar
      * Eliminar

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "reporte"
    

**Post-condición**  Se obtienen los reportes que tiene el proceso

**Propósito	**  Obtener los reportes que tiene el proceso

**Resumen	**  Permite obtener los reportes que tiene el proceso

