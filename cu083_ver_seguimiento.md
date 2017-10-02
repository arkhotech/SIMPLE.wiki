---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU083 - REALIZAR SEGUIMIENTO

**Caso de Uso	**  Realizar Seguimiento CU083

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "seguimiento", "operacion" o "super"

**Reglas de Negocio**

*  Solo se muestran los Trámites iniciados

*  Solo un usuario que tenga el rol "super" puede eliminar un trámite

*  Se muestran los siguientes datos de cada trámite:
    * Identificador
    * Usuario a quien fue asignado
    * Referencia de trámite
    * Descripción del trámite
    * Estado del Trámite (En curso o Completado)
    * Etapa actual
    * Fecha en que se realizó el trámite
    

**Post-condición**  Se hace seguimiento de los Trámites realizados por el usuario final

**Propósito	**  Hacer seguimiento de los Trámites realizados por el usuario final

**Resumen	**  Permite realizar el seguimiento de los Trámites registrando su Etapa actual, el responsable, fecha de asignación, entre otros

