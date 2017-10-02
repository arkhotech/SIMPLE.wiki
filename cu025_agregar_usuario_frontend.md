---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU025 - AGREGAR USUARIO FRONTEND

**Caso de Uso	**  Agregar Usuario FrontEnd CU025

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Usuarios ([CU024](cu024_obtener_usuarios_frontend))

**Reglas de Negocio**

*  Los datos del usuario se ingresan en la tabla "usuario"

*  Los grupos a los que pertenece el usuario se guarda en la tabla "usuario_grupo"

*  El usuario es asignado a la cuenta actual

*  Se pueden ingresar los siguientes datos de usuario:
    * Nombre de usuario (obligatorio - solo acepta letras, números y guión bajo)
    * Contraseña (obligatorio - debe tener como mínimo 6 caracteres)
    * Nombres (obligatorio)
    * Apellido paterno (obligatorio)
    * Apellido materno (obligatorio)
    * Correo electrónico
    * Si está disponible
    * Grupos a los que pertenece

**Post-condición**  Se crea un usuario

**Propósito	**  Crear un usuario

**Resumen	**  Se crea un usuario y se le asigna automáticamente la cuenta actual

 | Paso                                                                                                                                                                                                                              | Acción del Actor                                | Paso | Respuesta del Sistema                                                                                                                          | 
 | ----                                                                                                                                                                                                                              | -----------------                                | ---- | ---------------------                                                                                                                          | 
 | 1.                                                                                                                                                                                                                                | Presiona el botón "Nuevo"                       | 2.   | Despliega un formulario que permite ingresar los datos de un usuario                                                                           | 
 | 3.                                                                                                                                                                                                                                | Ingresa los datos y presiona el botón "Guardar" | 4.   | Valida que se ingresen los campos obligatorios, que los datos sean válidos y que el usuario y correo electrónico no existan en base de datos | 
 |                                                                                                                                                                                                                                   |                                                  | 5.   | Se guardan los datos en base de datos y se redirecciona a la página que muestra los usuarios                                                  | 
 | Cursos alternativos                                                                                                                                                                                                          ||||
 | 3.1                                                                                                                                                                                                                               | Presiona el botón "Cancelar"                    | 4.1  | Redirecciona la página que muestra los usuarios                                                                                               | 
 |                                                                                                                                                                                                                                   |                                                  | 4.2  | Si no se cumple con alguna de las validaciones indicadas, el usuario despliega el mensaje explicativo                                          | 

