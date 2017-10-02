---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU068 - IMPORTAR ACCION

**Caso de Uso	**  Importar Acción CU068

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Acciones ([CU064](cu064_obtener_acciones))

**Reglas de Negocio**

*  Los datos se ingresan a la tabla "accion"

*  Los datos se obtienen desde un archivo de texto plano en formato JSON

**Post-condición**  Se agrega una acción al proceso

**Propósito	**  Agrega una acción al proceso previamente guardado en un archivo

**Resumen	**  Permite agrega una acción al proceso a través de un archivo que tiene contiene los datos necesarios

