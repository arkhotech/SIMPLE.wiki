---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/api.php

----

 | Nombre Variable        | Descripción                                   | Tipo   | Representación Lógica|                                               
 | ---------------        | ------------                                   | ----   | ------------------------                                               
 | $tramite_id            | Parámetro de entrada                          | string | Identificador del trámite que se desea obtener                         | 
 | $data['title']         | Modelo que se envía a la vista                | string | Título de la vista                                                     | 
 | $data['content']       | Modelo que se envía a la vista                | string | Vista que mostrará                                                     | 
 | $data['cuenta']        | Modelo que se envía a la vista                | objeto | Datos de la cuenta actual que se envían a la vista                     | 
 | $cuenta                | Variable temporal                              | objeto | Datos de la cuenta para modificarlos                                    | 
 | $respuesta->validacion | Objeto que se envía como respuesta a la vista | bool   | Indica el estado de validación                                         | 
 | $respuesta->redirect   | Objeto que se envía como respuesta a la vista | string | Contiene la URI donde se redireccionará después de autenticar         | 
 | $respuesta->errores    | Objeto que se envía como respuesta a la vista | string | Contiene el mensaje de error que se enviará a la vista                 | 
 | $api_token             | Variable temporal                              | string | Recibe el token ingresado por el usuario                                | 
 | $cuenta->api_token     | Variable temporal                              | string | Token almacenado en la Cuenta                                           | 
 | $tramite               | Variable temporal                              | objeto | Datos del tramite seleccionado                                          | 
 | $offset                | Variable temporal                              | string | Recibe el token de la página                                           | 
 | $limit                 | Variable temporal                              | string | Recibe la cantidad máxima de registros que desea recibir               | 
 | $query                 | Variable temporal                              | string | Almacena una consulta SQL que se luego se ejecutará a la base de datos | 
 | $ntramites_restantes   | Variable temporal                              | string | Cantidad de trámites no mostrados                                      | 
 | $proceso               | Variable temporal                              | objeto | Datos del proceso seleccionado                                          | 
 | $etapa                 | Variable temporal                              | objeto | Datos de la Etapa seleccionada                                          | 

