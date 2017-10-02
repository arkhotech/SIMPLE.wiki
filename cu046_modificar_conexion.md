---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU046 - MODIFICAR CONEXION

**Caso de Uso	**  Modificar Conexión CU046

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Debe existir al menos una conexión creada en el proceso ([CU045](cu045_crear_conexion))

**Reglas de Negocio**

*  Los datos se actualizan en la tabla "conexion"

*  Los datos que se pueden modificar son:
    * Tarea destino
    * Regla (evaluación de lógica de negocio)
    

**Post-condición**  Se modifica una conexión en el modelo del proceso

**Propósito	**  Modificar una conexión en el modelo del proceso

**Resumen	**  Permite modificar una conexión en el modelo del proceso

