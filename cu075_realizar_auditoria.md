---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU075 - REALIZAR AUDITORIA

**Caso de Uso	**  Realizar Auditoria CU075

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "auditoria_operaciones"

*  La información que se muestra de cada auditoría es la siguiente:
    * Fecha
    * Proceso
    * Operación
    * Usuario
    * Motivo

*  El detalle dependerá de la tabla sobre la cual se haya realizado la auditoria, pudiendo ser:
    * Proceso
    * Tarea
    * Formulario
    * Documento
    * Acción
    

**Post-condición**  Se obtienen las acciones auditadas de un proceso

**Propósito	**  Obtener las acciones auditadas de un proceso

**Resumen	**  Permite realizar auditoria a los cambios realizados a los procesos de la cuenta

 | Paso | Acción del Actor                                                                 | Paso | Respuesta del Sistema  |                                                                                                              
 | ---- | -----------------                                                                 | ---- | ------------------------                                                                                                              
 | 1.   | Selecciona el menú "Auditoria"                                                   | 2.   | Despliega una tabla con las auditorias registradas de la cuenta, ordenadas por fecha desde la mas reciente a la mas antigua            | 
 | 3.   | Pincha el botón "Detalles" de la auditoria que necesita obtener mas información | 4.   | Despliega toda la información asociada a la auditoría ya sea la información del proceso, tarea, formulario, etc, según sea el caso | 

