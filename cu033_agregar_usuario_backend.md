---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU033 - AGREGAR USUARIO BACKEND

**Caso de Uso	**  Agregar Usuario BackEnd CU033

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  Se debe ejecutar el caso de uso Obtener Usuarios BackEnd ([CU032](cu032_obtener_usuarios_backend))

**Reglas de Negocio**

*  Los datos del usuario se ingresan en la tabla "usuario_backend"

*  El usuario es asignado a la cuenta actual

*  Se pueden ingresar los siguientes datos de usuario:
    * E-Mail (obligatorio)
    * Contraseña (obligatorio)
    * Nombres (obligatorio)
    * Apellidos (obligatorio)
    * Rol(es) (obligatorio)
    * Proceso(s)

*  Los roles que puede tener un usuario backend son los siguientes:
      * super: Tiene todos los privilegios del sistema
      * modelamiento: Permite modelar y diseñar el funcionamiento del trámite
      * seguimiento: Permite hacer seguimiento de los tramites
      * operacion: Permite hacer seguimiento y operaciones sobre los tramites como eliminación y edición
      * gestión: Permite acceder a reportes de gestión con privilegio de visualización
      * reportes: Permite acceder y configurar reportes de gestión y uso de la plataforma
      * desarrollo: Permite acceder a la API de desarrollo, para la integración con plataformas externas
      * configuracion: Permite configurar los usuarios y grupos de usuarios que tienen acceso al sistema

*  Si se escoge el rol "seguimiento", "gestion" o "reportes", se puede indicar exactamente a el o los procesos que se realizará la acción

**Post-condición**  Se crea un usuario que puede configurar el sitio

**Propósito	**  Crear un usuario que puede configurar el sitio

**Resumen	**  Se crea un usuario que puede configurar el sitio y se le asigna automáticamente la cuenta actual

 | Paso                                                                                                                                                                                                                    | Acción del Actor                                | Paso | Respuesta del Sistema                                                                                                                | 
 | ----                                                                                                                                                                                                                    | -----------------                                | ---- | ---------------------                                                                                                                | 
 | 1.                                                                                                                                                                                                                      | Presiona el botón "Nuevo"                       | 2.   | Despliega un formulario que permite ingresar los datos de un usuario backend                                                         | 
 | 3.                                                                                                                                                                                                                      | Ingresa los datos y presiona el botón "Guardar" | 4.   | Valida que se ingresen los campos obligatorios, que los datos sean válidos y que el correo electrónico no existan en base de datos | 
 |                                                                                                                                                                                                                         |                                                  | 5.   | Se guardan los datos en base de datos y se redirecciona a la página que muestra los usuarios                                        | 
 | Cursos alternativos                                                                                                                                                                                                ||||
 | 3.1                                                                                                                                                                                                                     | Presiona el botón "Cancelar"                    | 4.1  | Redirecciona la página que muestra los usuarios                                                                                     | 
 |                                                                                                                                                                                                                         |                                                  | 4.2  | Si no se cumple con alguna de las validaciones indicadas, se despliega el mensaje explicativo al usuario                             | 

