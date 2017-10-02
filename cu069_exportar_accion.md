---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU069 - EXPORTAR ACCION

**Caso de Uso	**  Exportar Acción CU069

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Acciones ([CU064](cu064_obtener_acciones))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "accion"

*  Los datos se entregan en un archivo de texto plano en formato JSON

*  El archivo generado tendrá el nombre del la acción y la extensión ".simple"

**Post-condición**  Se exporta la acción seleccionada del proceso

**Propósito	**  Exporta la acción seleccionada del proceso

**Resumen	**  Permite exportar en un archivo la acción seleccionada del proceso

