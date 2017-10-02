---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU056 - ELIMINAR CAMPO

**Caso de Uso	**  Modificar Campo CU056

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Formulario ([CU050](cu050_modificar_formulario))

**Reglas de Negocio**

*  Los datos se eliminan de la tabla "campo"
    

**Post-condición**  Se elimina un campo del formulario que se está editando

**Propósito	**  Eliminar un campo del formulario que se está editando

**Resumen	**  Permite eliminar un campo del formulario que se está editando. Cada campo se traduce en un componente de HTML que se muestra al usuario en el FrontEnd

 | Paso                                                                                                                                                               | Acción del Actor                                                       | Paso | Respuesta del Sistema                                     | 
 | ----                                                                                                                                                               | -----------------                                                       | ---- | ---------------------                                     | 
 | 1.                                                                                                                                                                 | Pincha en el botón con el ícono eliminar del campo que desea eliminar | 2.   | Despliega una ventana de confirmación de la eliminación | 
 | 3.                                                                                                                                                                 | Pincha el botón "Aceptar"                                              | 4.   | Elimina los datos del campo y recarga la página          | 
 | Cursos alternativos                                                                                                                                           ||||
 | 3.1                                                                                                                                                                | Pincha el botón "Cerrar"                                               | 4.1  | Se cancela la eliminación y se cierra la ventana         | 

