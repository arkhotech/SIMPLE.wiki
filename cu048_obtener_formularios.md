---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU048 - OBTENER FORMULARIOS

**Caso de Uso	**  Obtener Formularios CU048

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Procesos ([CU038](cu038_modificar_proceso))

**Reglas de Negocio**

*  Los datos se obtienen de la tabla "formulario"
    

**Post-condición**  Se obtienen los formularios asociados al proceso

**Propósito	**  Obtener los formularios asociados al proceso

**Resumen	**  Permite obtener los formularios asociados al proceso actual

 | Paso                                                                                                                                                                                                                                                      | Acción del Actor                    | Paso | Respuesta del Sistema                                                                                                                                                             | 
 | ----                                                                                                                                                                                                                                                      | -----------------                    | ---- | ---------------------                                                                                                                                                             | 
 | 1.                                                                                                                                                                                                                                                        | Selecciona la pestaña "Formularios" | 2.   | Valida que el usuario tiene permisos para obtener los formularios del proceso actual                                                                                              | 
 |                                                                                                                                                                                                                                                           |                                      | 3.   | Despliega una tabla con los nombres de los formularios asociados al proceso que se está editando y las acciones que se pueden realizar con cada uno; editar, exportar y eliminar | 
 | Cursos alternativos                                                                                                                                                                                                                                  ||||
 |                                                                                                                                                                                                                                                           |                                      | 2.1  | Si el usuario tiene distinto ID de cuenta que la cuenta que contiene el proceso, se retorna un mensaje explicativo al usuario                                                     | 

