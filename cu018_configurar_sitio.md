---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU018 - CONFIGURAR SITIO

**Caso de Uso	**  Configurar Sitio CU018

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

**Reglas de Negocio**

*  El formulario muestra los siguientes campos:
    * "Nombre” no se puede modificar, solo lectura
    * “Nombre largo” es obligatorio, corresponde al título del sitio
    * "Mensaje de Bienvenida"
    * "Logo", imagen que se mostrará como logo del sitio
    * "Habilitar descarga masiva"

*  Los datos modificados se guardan en la tabla Cuenta

**Post-condición**  Se modifican los datos del sitio (cuenta)

**Propósito	**  Modificar los datos del sitio (cuenta)

**Resumen	**  Modificar los datos del sitio que verá el usuario al crear la cuenta

