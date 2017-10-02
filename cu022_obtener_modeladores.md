---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU022 - OBTENER MODELADORES

**Caso de Uso	**  Obtener Modeladores CU022

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

**Reglas de Negocio**

*  Los modeladores se obtienen de la tabla "Config" con el idpar = "2"

*  Para conocer el modelador seleccionado actualmente se obtiene de la tabla "CuentaHasConfig" con el idpar = "2"

*  Las formas de modelador son las siguiente:
    * Curvo
    * Recto
    * Diagrama de Flujo
    * Curvo Ligero

**Post-condición**  Mostrar los modeladores disponibles

**Propósito	**  Obtener los modeladores que se pueden usar

**Resumen	**  Se muestran los modeladores se pueden usar

