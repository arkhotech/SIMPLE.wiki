---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU062 - EXPORTAR DOCUMENTO

**Caso de Uso	**  Exportar Documento CU062

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Documentos ([CU057](cu057_obtener_documentos))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "documento"

*  Los datos se entregan en un archivo de texto plano en formato JSON

*  El archivo generado tendrá el nombre del documento y la extensión ".simple"

**Post-condición**  Se exporta los datos del documento seleccionado del proceso

**Propósito	**  Exporta los datos del documento seleccionado del proceso

**Resumen	**  Permite exportar en un archivo los datos del documento seleccionado del proceso

