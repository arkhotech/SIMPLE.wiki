---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU038 - MODIFICAR PROCESO

**Caso de Uso	**  Modificar Proceso CU038

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Procesos ([CU036](cu036_obtener_procesos))

**Reglas de Negocio**

*  Recibe el identificador del proceso que se desea modificar

*  Todo modelo de procesos debe tener asociada de manera obligatoria una tarea de inicio, y a su vez puede tener una o varias tareas finales

**Post-condición**  Se modifica un proceso

**Propósito	**  Modificar un proceso

**Resumen	**  Se modifica un proceso para la cuenta actual

