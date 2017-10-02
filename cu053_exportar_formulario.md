---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU053 - EXPORTAR FORMULARIO

**Caso de Uso	**  Exportar Formulario CU053

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Formularios ([CU048](cu048_obtener_formularios))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "formulario"

*  Los campos del formulario se obtienen de la tabla "campo"

*  Los datos se entregan en un archivo de texto plano en formato JSON

*  El archivo generado tendrá el nombre del formulario y la extensión ".simple"

**Post-condición**  Se exporta los datos del formulario seleccionado del proceso, incluidos sus campos

**Propósito	**  Exporta los datos del documento seleccionado del proceso, incluidos sus campos

**Resumen	**  Permite exportar en un archivo los datos del formulario seleccionado del proceso, incluidos sus campos

