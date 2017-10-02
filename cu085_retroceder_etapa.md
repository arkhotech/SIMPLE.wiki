---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU085 - RETROCEDER ETAPA

**Caso de Uso	**  Retroceder Etapa CU085

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "seguimiento", "operacion" o "super"

*  Se debe ejecutar el caso de uso Realizar Seguimiento ([CU082](cu083_ver_seguimiento))

**Reglas de Negocio**

*  Los datos se modifican de la tabla “etapa”

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea eliminar el documento

*  La eliminación se realiza de forma física en la base de datos

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación "Retroceso a Etapa"
    

**Post-condición**  Se elimina una Etapa del Trámite

**Propósito	**  Eliminar una Etapa del Trámite

**Resumen	**  Permite eliminar una Etapa del Trámite

