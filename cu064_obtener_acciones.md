---
layout: liquibase
lang: en
---
    CASO DE USO CU064 - OBTENER ACCIONES

**Caso de Uso	**  Obtener Acciones CU064

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](app/simple/cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Proceso ([CU038](app/simple/cu038_modificar_proceso))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "accion"
    

**Post-condición**  Se obtienen las acciones asociadas al proceso

**Propósito	**  Obtener las acciones asociadas al proceso

**Resumen	**  Permite obtener las acciones asociadas al proceso que se está editando

