---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU012 - EDITAR USUARIOS BACKEND

**Caso de Uso	**  Editar Usuarios BackEnd CU012

**Actores	**  Usuario Manager

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado (CU001)

*  Se deben haber obtenido los usuarios backend (CU010)

*  Debe existir al menos un usuario backend en base de datos

**Reglas de Negocio**

*  Un usuario backend pertenece a una única cuenta

*  Un usuario backend puede tener uno o mas de los siguientes roles:
    * super: Tiene todos los privilegios del sistema
    * modelamiento: Permite modelar y diseñar el funcionamiento del trámite
    * seguimiento: Permite hacer seguimiento de los trámites
    * operacion: Permite hacer seguimiento y operaciones sobre los trámites como eliminación y edición
    * gestion: Permite acceder a reportes de gestión con privilegio de visualización
    * reportes: Permite acceder y configurar reportes de gestión y uso de la plataforma
    * desarrollo: Permite acceder a la API de desarrollo, para la integración con plataformas externas
    * configuracion: Permite configurar los usuarios y grupos de usuarios que tienen acceso al sistema

*  La contraseña es un campo opcional, pero en caso de ingresar datos, debe tener 6 caracteres como mínimo

**Post-condición**  Se modifican los datos de un usuario backend

**Propósito	**  Modificar los datos de un usuario backend

**Resumen	**  Se modifican los datos de un usuario backend

 | Paso                      | Acción del Actor                                           | Paso | Respuesta del Sistema  |                                                                 
 | ----                      | -----------------                                           | ---- | ------------------------                                                                 
 | 1.                        | Presiona el botón "Crear Usuario"                          | 2.   | Se despliega el formulario que permite ingresar los datos del usuario backend             | 
 | 3.                        | Ingresa los datos necesarios y presiona el botón "Guardar" | 4.   | Verifica que se ingresen datos válidos en cada campo                                     | 
 |                           |                                                             | 5.   | Inserta los valores en la tabla "UsuarioBackend" y envía un mensaje de éxito al usuario | 
 | Cursos alternativos  ||||
 | 3.1                       | Si algún campo no cumple con las reglas del formulario     | 4.1  | Retorna un mensaje indicando los campos que necesitan ser corregidos                      | 
 | 3.2                       | Se presiona el botón “Cancelar”                        | 5.1  | Redirecciona a la página que muestra los usuarios                                        | 

