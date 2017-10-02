---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU064 - OBTENER ACCIONES

**Caso de Uso	**  Obtener Acciones CU064

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Proceso ([CU038](cu038_modificar_proceso))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "accion"
    

**Post-condición**  Se obtienen las acciones asociadas al proceso

**Propósito	**  Obtener las acciones asociadas al proceso

**Resumen	**  Permite obtener las acciones asociadas al proceso que se está editando

