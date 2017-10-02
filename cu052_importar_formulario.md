---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU052 - IMPORTAR FORMULARIO

**Caso de Uso	**  Importar Documento CU052

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Formularios ([CU048](cu048_obtener_formularios))

**Reglas de Negocio**

*  Los datos se ingresan a la tabla "formulario"

*  Los campos del formulario se ingresan en la tabla "campo"

*  Los datos se obtienen desde un archivo de texto plano en formato JSON

**Post-condición**  Se agrega un formulario al  proceso

**Propósito	**  Agregar un formulario al proceso previamente guardado en un archivo

**Resumen	**  Permite agregar un formulario, junto con sus campos, al proceso a través de un archivo que tiene contiene los datos necesarios

