---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: manager/autenticacion.php

----

 | Nombre Variable        | Descripción                                   | Tipo   | Representación Lógica|                                                        
 | ---------------        | ------------                                   | ----   | ------------------------                                                        
 | $data['redirect']      | Modelo que se envia a la vista                 | string | Contiene la URI donde se redireccionará despues de autenticar                   | 
 | $respuesta->validacion | Objeto que se envía como respuesta a la vista | bool   | Indica el estado de validacion                                                   | 
 | $respuesta->redirect   | Objeto que se envía como respuesta a la vista | string | Contiene la URI donde se redireccionará despues de autenticar                   | 
 | $respuesta->errores    | Objeto que se envía como respuesta a la vista | string | Contiene el mensaje de error que se enviará a la vista                          | 
 | $autorizacion          | Variable temporal                              | bool   | Recibe la respuesta del método validar_acceso() del modelo UsuarioManagerSesion | 

