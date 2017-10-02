---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU041 - EXPORTAR PROCESO

**Caso de Uso	**  Exportar Proceso CU041

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Procesos ([CU036](cu036_obtener_procesos))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "proceso"

*  Las tareas se obtienen de la tabla "tarea"

*  Los documentos del proceso se obtienen de la tabla "documento"

*  Los formularios del proceso se obtienen de la tabla "formulario"

*  Los campos del formulario se obtienen de la tabla "campo"

*  Las acciones del proceso se obtienen de la tabla "accion"

*  Los datos se entregan en un archivo de texto plano en formato JSON

*  El archivo generado tendrá el nombre del proceso y la extensión ".simple"

**Post-condición**  Se exporta los datos del proceso seleccionado del proceso, incluidos sus documentos, formularios y acciones

**Propósito	**  Exporta los datos del documento seleccionado del proceso, incluidos sus documentos, formularios y acciones

**Resumen	**  Permite exportar en un archivo los datos del formulario seleccionado del proceso, incluidos sus documentos, formularios y acciones

