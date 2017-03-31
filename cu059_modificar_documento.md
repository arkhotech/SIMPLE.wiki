---
layout: liquibase
lang: en
---
    CASO DE USO CU059 - MODIFICAR DOCUMENTO

**Caso de Uso	**  Modificar Documento CU059

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos un documento creado para el proceso ([CU058](app/simple/cu058_crear_documento))

*  Se debe ejecutar el caso de uso Obtener Documentos ([CU057](app/simple/cu057_obtener_documentos))

**Reglas de Negocio**

*  Los datos se actualizan en la tabla "documento"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea modificar el documento

*  Permite modificar los datos del documento especificados en el caso de uso Crear Documento ([CU058](app/simple/cu058_crear_documento))

**Post-condición**  Se modifican los datos de un documento del proceso

**Propósito	**  Modificar los datos de un documento del proceso

**Resumen	**  Permite modificar los datos de un documento del proceso

