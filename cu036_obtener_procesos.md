---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU036 - OBTENER PROCESOS

**Caso de Uso	**  Obtener Procesos CU036

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

**Reglas de Negocio**

*  Los datos se obtienen desde la tabla "proceso"

*  Se obtienen los siguientes datos de cada proceso:
    * Identificador de proceso
    * Nombre de proceso

**Post-condición**  Se muestran los procesos que existen en la cuenta actual

**Propósito	**  Mostrar los procesos que existen en la cuenta actual

**Resumen	**  Se muestran los procesos que existen en la cuenta actual

