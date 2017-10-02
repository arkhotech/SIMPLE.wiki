---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU023 - SELECCIONAR MODELADORES

**Caso de Uso	**  Seleccionar Modeladores CU023

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso Obtener Modeladores (CU022)

**Reglas de Negocio**

*  Los modeladores usan el idpar = “2” de la tabla “CuentaHasConfig”

*  Las formas de modelador son las siguiente:
    * Curvo
    * Recto
    * Diagrama de Flujo
    * Curvo Ligero

**Post-condición**  Mostrar los modeladores disponibles

**Propósito	**  Obtener los modeladores que se pueden usar

**Resumen	**  Se muestran los modeladores se pueden usar

