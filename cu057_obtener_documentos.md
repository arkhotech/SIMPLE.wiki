---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU057 - OBTENER DOCUMENTOS

**Caso de Uso	**  Obtener Documentos CU057

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Proceso ([CU038](cu038_modificar_proceso))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "documento"
    

**Post-condición**  Se obtienen los documentos asociados al proceso

**Propósito	**  Obtener los documentos asociados al proceso

**Resumen	**  Permite obtener los documentos asociados al proceso actual

 | Paso                                                                                                                                                                                                                                                                   | Acción del Actor                   | Paso | Respuesta del Sistema                                                                                                                                                                           | 
 | ----                                                                                                                                                                                                                                                                   | -----------------                   | ---- | ---------------------                                                                                                                                                                           | 
 | 1.                                                                                                                                                                                                                                                                     | Selecciona la pestaña "Documentos" | 2.   | Valida que el usuario tiene permisos para obtener los documentos del proceso actual                                                                                                             | 
 |                                                                                                                                                                                                                                                                        |                                     | 3.   | Despliega una tabla con los nombres de los documentos asociados al proceso que se está editando y las acciones que se pueden realizar con cada uno; editar, exportar, previsualizar y eliminar | 
 | Cursos alternativos                                                                                                                                                                                                                                               ||||
 |                                                                                                                                                                                                                                                                        |                                     | 2.1  | Si el usuario tiene distinto ID de cuenta que la cuenta que contiene el proceso, se retorna un mensaje explicativo al usuario                                                                   | 

