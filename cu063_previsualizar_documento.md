---
layout: liquibase
lang: en
---
    CASO DE USO CU063 - PREVISUALIZAR DOCUMENTO

**Caso de Uso	**  Previsualizar Documento CU063

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos un documento creado para el proceso ([CU058](app/simple/cu058_crear_documento))

*  Se debe ejecutar el caso de uso Obtener Documentos ([CU057](app/simple/cu057_obtener_documentos))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "documento"

**Post-condición**  Se muestra el documento tal cual como lo verá el usuario final

**Propósito	**  Mostrar el documento tal cual como lo verá el usuario final

**Resumen	**  Permite visualizar el documento tal cual como lo verá el usuario final

