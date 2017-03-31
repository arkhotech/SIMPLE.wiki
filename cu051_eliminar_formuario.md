---
layout: liquibase
lang: en
---
    CASO DE USO CU051 - ELIMINAR FORMULARIO

**Caso de Uso	**  Eliminar Formulario CU051

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos un formulario creado para el proceso ([CU049](app/simple/cu049_crear_formulario))

*  Se debe ejecutar el caso Obtener Formularios ([CU048](app/simple/cu048_obtener_formularios))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "formulario"

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea eliminar el formulario

*  La eliminación se realiza de forma física en la base de datos

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación “Eliminación de Formulario”

**Post-condición**  Se elimina un formulario del proceso

**Propósito	**  Eliminar un formulario del proceso

**Resumen	**  Permite eliminar un formulario del proceso

