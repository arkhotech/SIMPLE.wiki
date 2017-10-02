---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU054 - MODIFICAR CAMPO

**Caso de Uso	**  Modificar Campo CU054

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Formulario ([CU050](cu050_modificar_formulario))

**Reglas de Negocio**

*  Los datos se modifican en la tabla "campo"

*  No se puede cambiar el tipo de campo
    

**Post-condición**  Se modifica un campo del formulario que se está editando

**Propósito	**  Modificar un campo del formulario que se está editando

**Resumen	**  Permite modificar un campo del formulario que se está editando. Cada campo se traduce en un componente de HTML que se muestra al usuario en el FrontEnd

 | Paso                                                                                                                                                                                                    | Acción del Actor                                                      | Paso | Respuesta del Sistema                                                                         | 
 | ----                                                                                                                                                                                                    | -----------------                                                      | ---- | ---------------------                                                                         | 
 | 1.                                                                                                                                                                                                      | Pincha en el botón con el ícono editar del campo que desea modificar | 2.   | Despliega una ventana con los datos del campo seleccionado, los cuales pueden ser modificados | 
 | 3.                                                                                                                                                                                                      | Ingresa los valores necesarios y pincha el botón "Guardar"            | 4.   | Guarda los datos del campos y recarga la página                                              | 
 | Cursos alternativos                                                                                                                                                                                ||||
 | 3.1                                                                                                                                                                                                     | Pincha el botón "Cerrar"                                              | 4.1  | Se cancela la modificación y se cierra la ventana                                            | 

