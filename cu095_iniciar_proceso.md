---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU095 - INICIAR PROCESO

**Caso de Uso	**  Iniciar Proceso CU095

**Actores	**  Usuario FrontEnd

**Referencias**  

*  /controllers/tramites.php

*  /controllers/etapas.php

**Pre-condición** 

*  El actor debe estar autenticado según sea la configuración del proceso:
    * Usuario público
    * Usuario registrado
    * Usuario registrado con ClaveUnica
    * Usuario registrado que pertenece a un grupo específico

**Reglas de Negocio**

*  El usuario debe contar con los permisos para iniciar un proceso como trámite

*  Al iniciar el proceso, se crea el trámite con la etapa inicial, y ésta con la tarea inicial

*  Si la tarea tiene configurada que debe enviar una notificación al usuario, entonces se envía un correo al usuario que se le asigna la tarea

**Post-condición**  Se crea un trámite asociado a un proceso

**Propósito	**  Comenzar a realizar un trámite asociado a un proceso

**Resumen	**  Se inicia un trámite asociado a un proceso con todas sus etapas y tareas

