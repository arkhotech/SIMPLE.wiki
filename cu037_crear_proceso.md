---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU037 - CREAR PROCESO

**Caso de Uso	**  Crear Proceso CU037

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Procesos ([CU036](cu036_obtener_procesos))

**Reglas de Negocio**

*  Los datos se ingresan en la tabla "proceso"

*  Un proceso pertenece a una Cuenta

*  Un proceso tiene uno o mas Trámites

*  Un proceso tiene una o mas Tareas

*  Un proceso tiene uno o mas Fomrularios

*  Un proceso tiene uno o mas Documentos

*  Un proceso tiene una o mas Acciones

*  Un proceso tiene uno o mas Reportes

*  Todo modelo de procesos debe tener asociada de manera obligatoria una tarea de inicio, y a su vez puede tener una o varias tareas finales

**Post-condición**  Se crea un nuevo proceso

**Propósito	**  Crear un proceso

**Resumen	**  Se crea un proceso para la cuenta actual

