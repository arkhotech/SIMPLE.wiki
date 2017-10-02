---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU084 - ELIMINAR TRAMITE

**Caso de Uso	**  Eliminar Trámite CU084

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Realizar Seguimiento ([CU082](cu083_ver_seguimiento))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla “tramite”

*  El usuario debe ser de la misma cuenta, que el proceso del cual se desea eliminar el documento

*  La eliminación se realiza de forma física en la base de datos

*  Se guarda un registro en la tabla “auditoria_operaciones”, con la operación “Eliminación de Trámite”
    

**Post-condición**  Se elimina un Trámite realizado por el usuario final

**Propósito	**  Eliminar un Trámite realizado por el usuario final

**Resumen	**  Permite eliminar un Trámite realizado por el usuario final

