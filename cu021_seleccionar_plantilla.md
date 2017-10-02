---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU021 - SELECCIONAR PLANTILLA

**Caso de Uso	**  Seleccionar Plantilla CU021

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso Obtener Plantillas (CU019)

**Reglas de Negocio**

*  La plantilla por defecto que usan los sitios es la que tiene el identificador "1"

*  Las plantillas usan el idpar = "1" de la tabla "CuentaHasConfig"

**Post-condición**  Se selecciona la plantilla que usará el sitio

**Propósito	**  Seleccionar la plantilla que usará el sitio

**Resumen	**  Se selecciona la plantilla que usará el sitio

