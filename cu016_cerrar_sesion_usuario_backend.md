---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU016 - CERRAR SESIÓN USUARIO BACKEND

**Caso de Uso	**  Cerrar Sesión Usuario BackEnd CU016

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El usuario debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

**Reglas de Negocio**

**Post-condición**  Se elimina el ID de usuario de la sesión

**Propósito	**  Eliminar la sesión del usuario

**Resumen	**  El usuario cierra sesión

 | Paso | Acción del Actor       | Paso | Respuesta del Sistema  |                                                            
 | ---- | -----------------       | ---- | ------------------------                                                            
 | 1.   | Pincha "Cerrar Sesión" | 2.   | Elimina el ID de usuario de la sesión y redirecciona a la página de autenticación | 

