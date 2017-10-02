---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: manager/usuarios.php

----

 | Nombre Variable        | Descripción                                   | Tipo   | Representación Lógica                                                                               | 
 | ---------------        | ------------                                   | ----   | -----------------------                                                                               | 
 | $data['usuarios']      | Modelo que se envía a la vista                | object | Contiene los datos de los usuarios de la tabla UsuarioBackend                                         | 
 | $data['title']         | Modelo que se envía a la vista                | string | Contiene el título que se mostrará en la vista                                                      | 
 | $data['content']       | Modelo que se envía a la vista                | string | Contiene la vista que se cargará en la página                                                       | 
 | $usuario_id            | Parámetro de entrada de acción               | int    | Parámetro de entrada de acción editar, que contiene el identificador del usuario que se va a editar | 
 | $usuario               | Variable temporal                              | object | Contiene los datos de los usuarios de la tabla UsuarioBackend                                         | 
 | $data['usuario']       | Modelo que se envía a la vista                | string | Recibe los datos del usuario a modificar o crear                                                      | 
 | $data['cuentas']       | Modelo que se envía a la vista                | object | Contiene los datos de la tabla cuenta                                                                 | 
 | $respuesta->validacion | Objeto que se envía como respuesta a la vista | bool   | Indica el estado de validación                                                                       | 
 | $respuesta->redirect   | Objeto que se envía como respuesta a la vista | string | Contiene la URI donde se redireccionará despues de autenticar                                        | 
 | $respuesta->errores    | Objeto que se envía como respuesta a la vista | string | Contiene el mensaje de error que se enviará a la vista                                               | 
 | $usuario->email        | Propiedad del objeto usuario                   | string | Correo electronico del usuario                                                                        | 
 | $usuario->nombre       | Propiedad del objeto usuario                   | string | Nombre del usuario                                                                                    | 
 | $usuario->apellidos    | Propiedad del objeto usuario                   | string | Apellidos del usuario                                                                                 | 
 | $usuario->Cuenta       | Propiedad del objeto usuario                   | string | Cuenta a la que pertenece el usuario                                                                  | 
 | $usuario->rol          | Propiedad del objeto usuario                   | string | Rol(es) que tiene el usuario                                                                          | 

