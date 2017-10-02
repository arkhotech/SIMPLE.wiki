---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU061 - IMPORTAR DOCUMENTO

**Caso de Uso	**  Importar Documento CU061

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Documentos ([CU057](cu057_obtener_documentos))

**Reglas de Negocio**

*  Los datos se ingresan a la tabla "documento"

*  Los datos se obtienen desde un archivo de texto plano en formato JSON

**Post-condición**  Se agrega un documento al  proceso

**Propósito	**  Agregar un documento al proceso previamente guardado en un archivo

**Resumen	**  Permite agregar un documento al proceso a través de un archivo que tiene contiene los datos necesarios

