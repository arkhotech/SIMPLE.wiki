---
layout: liquibase
lang: en
---
    CASO DE USO CU073 - MODIFICAR AGENDA

**Caso de Uso	**  Modificar Agenda CU073

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una agenda creada para la cuenta ([CU071](app/simple/cu072_crear_agenda))

*  Se debe ejecutar el caso de uso Obtener Agendas ([CU069](app/simple/cu070_obtener_agendas))

**Reglas de Negocio**

*  Los datos se modifican del microservicio de Agenda

*  La edición de una agenda no eliminará registros de citas futuras o actuales

*  Permite modificar los datos de una agenda, según los datos especificados en el caso de uso Crear Agenda ([CU071](app/simple/cu072_crear_agenda))

**Post-condición**  Se modifican los datos de una agenda de la cuenta

**Propósito	**  Modificar los datos de una agenda de la cuenta

**Resumen	**  Permite modificar los datos de una agenda de la cuenta

