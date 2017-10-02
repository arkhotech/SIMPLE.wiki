---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU004 - CREAR CUENTA

**Caso de Uso	**  Crear Cuenta CU004

**Actores	**  Usuario Manager

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado (CU001)

*  Se deben obtener las cuentas previamente (CU003)

**Reglas de Negocio**

*  La cuenta es el subdominios generado en la plataforma

*  Una cuenta contiene los siguientes campos:
    * Nombre, se usará como subdominio, por lo tanto, no puede tener espacios y debe ser escrito en minúscula
    * Nombre largo, nombre mas descriptivo de la cuenta
    * Mensaje de bienvenida, contiene un mensaje que se mostrará en la aplicación FrontEnd (opcional)
    * Logo, contiene una imagen que se mostrará en como logo en la aplicación FrontEnd (opcional)
    * Dominio, 

*  Cada cuenta tiene su propia agenda

*  Agenda es un servicio que contiene las citas y días feriados

**Post-condición**  Se crea una cuenta

**Propósito	**  Crear una cuenta

**Resumen	**  Se crea una cuenta

 | Paso                      | Acción del Actor                                                                     | Paso | Respuesta del Sistema  |                                                                                                
 | ----                      | -----------------                                                                     | ---- | ------------------------                                                                                                
 | 1.                        | Presiona el botón "Crear Cuenta"                                                     | 2.   | Despliega un formulario en donde se pueden ingresar los siguientes campos: nombre, nombre largo, mensaje, logo y dominio | 
 | 3.                        | Ingresa los datos necesarios y presiona el botón "Guardar"                           | 4.   | Se ingresan los datos en la tabla "cuenta" para luego asociarla a la agenda. Se muestra un mensaje de éxito al usuario  | 
 | Cursos alternativos  ||||
 | 3.1                       | Si no se ingresan datos en los campos obligatorios, se retorna un mensaje explicativo | 4.1  | Si ocurre algún error en el proceso, se hace rollback y se envía un mensaje explicativo                                | 
 | 3.2                       | Se presiona el botón "Cancelar"                                                      | 4.2  | Redirecciona a la página que muestra las cuentas                                                                        | 

