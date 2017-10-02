---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU042 - CREAR TAREA

**Caso de Uso	**  Crear Tarea CU042

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Procesos ([CU038](cu038_modificar_proceso))

**Reglas de Negocio**

*  Los datos se insertan en la tabla "tarea"

*  Una tarea pertenece a un Proceso

*  Una tarea puede tener una o mas Etapas

*  Una tarea tiene una o mas Conexiones

*  Una tarea puede tener uno o mas Pasos

*  Una tarea puede tener uno o mas Eventos

*  Una tarea puede tener uno o mas Grupos de Usuarios

*  Una tarea puede tener uno o mas Eventos Externos

**Post-condición**  Se crea una tarea en el modelo del proceso

**Propósito	**  Crear una tarea en el modelo del proceso

**Resumen	**  Permite generar una nueva tarea en el modelo del proceso

