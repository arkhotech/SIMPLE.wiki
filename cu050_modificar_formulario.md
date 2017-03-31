---
layout: liquibase
lang: en
---
    CASO DE USO CU050 - MODIFICAR FORMULARIO

**Caso de Uso	**  Modificar Formulario CU050

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos un formulario creado para el proceso ([CU049](app/simple/cu049_crear_formulario))

*  Se debe ejecutar el caso Obtener Formularios ([CU048](app/simple/cu048_obtener_formularios))

**Reglas de Negocio**

*  Los datos se actualizan en la tabla "formulario"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea modificar el formulario

*  Permite modificar el nombre del formulario

*  Un formulario contiene uno o mas campos

*  Los campos se pueden ordenar usando *draw and drop* 

**Post-condición**  Se modifica un formulario del proceso

**Propósito	**  Modificar un formulario del proceso

**Resumen	**  Permite modificar un formulario del proceso

