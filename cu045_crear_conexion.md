---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU045 - CREAR CONEXION

**Caso de Uso	**  Crear Conexión CU045

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Deben existir al menos dos tareas en el modelo de procesos

**Reglas de Negocio**

*  Los datos se insertan en la tabla "conexion"

*  Una Conexión pertenece a una Tarea

*  Existen 5 tipos de conexiones:
    * Secuencial: Permite unir dos tareas del modelo de procesos de forma secuencial
    * Evaluación: Permite unir dos o más tareas del modelo de procesos, mediante una evaluación de lógica de negocio
    * Paralelo: Permite realizar dos o más tareas de forma paralela luego de la ejecución de una tarea en particular
    * Paralelo con Evaluación: Permite realizar dos o más tareas de forma paralela luego de la ejecución y evaluación de una regla de negocio de una o varias tareas
    * Unión: Permite unir dos tareas realizadas de forma paralela, para asociarlas de tal forma que el flujo siga de forma lineal

**Post-condición**  Se crea una conexión entre dos tareas del modelo de proceso

**Propósito	**  Crear una conexión entre dos tareas del modelo de proceso

**Resumen	**  Permite unir dos tareas del modelo de procesos

