---
layout: liquibase
lang: en
---
    CASO DE USO CU060 - ELIMINAR DOCUMENTO

**Caso de Uso	**  Eliminar Documento CU060

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos un documento creado para el proceso ([CU058](app/simple/cu058_crear_documento))

*  Se debe ejecutar el caso de uso Obtener Documentos ([CU057](app/simple/cu057_obtener_documentos))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "documento"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea eliminar el documento

*  La eliminación se realiza de forma física en la base de datos

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación “Eliminación de Documento”

**Post-condición**  Se elimina un documento del proceso

**Propósito	**  Eliminar un documento del proceso

**Resumen	**  Permite eliminar un documento del proceso

