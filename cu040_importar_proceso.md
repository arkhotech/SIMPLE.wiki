---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU040 - IMPORTAR PROCESO

**Caso de Uso	**  Importar Proceso CU040

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Procesos ([CU036](cu036_obtener_procesos))

**Reglas de Negocio**

*  Los datos se ingresan a la tabla "proceso"

*  Los documentos del proceso se ingresan en la tabla "documento"

*  Los formularios del proceso se ingresan en la tabla "formulario"

*  Los campos del formulario se ingresan en la tabla "campo"

*  Las acciones del proceso se ingresan en la tabla "accion"

*  Las tareas del proceso se ingresan a la tabla "tarea"

*  Los datos se obtienen desde un archivo de texto plano en formato JSON

**Post-condición**  Se agrega un proceso a la cuenta que se está configurando

**Propósito	**  Agregar un proceso a la cuenta que se está configurando

**Resumen	**  Permite agregar un proceso completo a la cuenta, con sus documentos, formularios, acciones, tareas y conexiones, a través de un archivo que tiene contiene los datos

