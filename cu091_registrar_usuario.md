---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU091 - REGISTRAR USUARIO

**Caso de Uso	**  Registrar Usuario CU091

**Actores	**  Usuario FrontEnd

**Referencias**  

*  /controllers/autenticacion.php

**Pre-condición** 

**Reglas de Negocio**

*  Los datos del usuario se ingresan en la tabla "usuario"

*  El usuario queda asociado a la cuenta (sitio) en que se encuentra

*  Se pueden ingresar los siguientes datos de usuario:
    * Nombre de usuario (obligatorio - solo acepta letras, números y guión bajo)
    * Nombres (obligatorio)
    * Apellido paterno (obligatorio)
    * Apellido materno (obligatorio)
    * Contraseña (obligatorio - debe tener como mínimo 6 caracteres)
    * Correo electrónico (obligatorio)

**Post-condición**  Se registra un usuario para usarlo en el módulo FrontEnd de SIMPLE

**Propósito	**  Registrar un usuario en el módulo FrontEnd de SIMPLE

**Resumen	**  Se crea un usuario para usar en el módulo FrontEnd de SIMPLE

