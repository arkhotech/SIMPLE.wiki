---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU097 - CONTINUAR TRAMITE INICIADO

**Caso de Uso	**  Continuar Trámite Iniciado CU097

**Actores	**  Usuario FrontEnd

**Referencias**  

*  /controllers/etapas.php

**Pre-condición** 

*  El actor debe estar autenticado

*  Se debe haber ejecutado el caso de uso Obtener Trámites Iniciados ([CU095](cu096_obtener_tramites_iniciados))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "etapa"

*  El usuario debe tener permisos para editar la etapa

**Post-condición**  Se continua realizando un trámite ya iniciado por el usuario y que aún no están finalizado

**Propósito	**  Continuar realizando un trámite ya iniciado por el usuario y que aún no están finalizado

**Resumen	**  Permite continuar realizando un trámite ya iniciado por el usuario y que aún no están finalizado

