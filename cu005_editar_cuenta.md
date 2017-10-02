---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU005 - EDITAR CUENTA

**Caso de Uso	**  Editar Cuenta CU005

**Actores	**  Usuario Manager

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado (CU001)

*  Se deben obtener las cuentas previamente (CU003)

**Reglas de Negocio**

*  Los campos "Nombre", "Nombre largo" y "Dominio" son obligatorios

*  El campo "Nombre" no puede tener espacios

**Post-condición**  Se modifican los datos de una cuenta

**Propósito	**  Modificar los datos de una cuenta

**Resumen	**  Modificar los datos de una cuenta

 | Paso                      | Acción del Actor                                                                     | Paso | Respuesta del Sistema  |                                                                                                             
 | ----                      | -----------------                                                                     | ---- | ------------------------                                                                                                             
 | 1.                        | Presiona el botón "Editar" de la cuenta que se desea editar                          | 2.   | Despliega un formulario en donde se pueden modificar los siguientes campos: nombre, nombre largo, mensaje, logo y dominio             | 
 | 3.                        | Modifica los datos necesarios y presiona el botón "Guardar"                          | 4.   | Se modifican los datos de la tabla "cuenta" para luego modificar los datos del calendario. Se muestra un mensaje de éxito al usuario | 
 | Cursos alternativos  ||||
 | 3.1                       | Si no se ingresan datos en los campos obligatorios, se retorna un mensaje explicativo | 4.1  | Si ocurre algún error en el proceso, se hace rollback y se envía un mensaje explicativo                                             | 
 | 3.2                       | Se presiona el botón "Cancelar"                                                      | 4.2  | Redirecciona a la página que muestra las cuentas                                                                                     | 

