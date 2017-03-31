---
layout: liquibase
lang: en
---
    CASO DE USO CU074 - ELIMINAR AGENDA

**Caso de Uso	**  Eliminar Agenda CU074

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "agenda" y/o "super"

*  Debe existir al menos una agenda creada para la cuenta ([CU071](app/simple/cu072_crear_agenda))

*  Se debe ejecutar el caso de uso Obtener Agendas ([CU069](app/simple/cu070_obtener_agendas))

**Reglas de Negocio**

*  Los datos se eliminan del microservicio de Agenda

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación “Eliminar Agenda”

*  No se puede eliminar la agenda si tiene citas asignadas

**Post-condición**  Se elimina una agenda de la cuenta

**Propósito	**  Eliminar una agenda de la cuenta

**Resumen	**  Permite eliminar una agenda de la cuenta

