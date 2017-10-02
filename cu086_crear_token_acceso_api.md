---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU086 - CREAR TOKEN DE ACCESO A LA API

**Caso de Uso	**  Crear Token de Acceso a la API CU086

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "desarrollo" o "super"

**Reglas de Negocio**

*  El token se guarda en el campo "api_token" de la tabla "cuenta"

*  El token de acceso es un código de máximo 32 caracteres
    

**Post-condición**  Se crea el token para acceder a los datos de la cuenta a través de la API de SIMPLE

**Propósito	**  Crear el token para acceder a los datos de la cuenta a través de la API de SIMPLE

**Resumen	**  Permite crear el token para acceder a los datos de la cuenta a través de la API de SIMPLE 

