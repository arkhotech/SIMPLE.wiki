---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU065 - CREAR ACCION

**Caso de Uso	**  Crear Acción CU065

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Acciones ([CU064](cu064_obtener_acciones))

**Reglas de Negocio**

*  Los datos se insertan en la tabla "accion"

*  Una Acción pertenece a un Proceso

*  Una Acción puede tener uno o mas Eventos

*  Se debe ingresar los siguientes datos:
    * Nombre
    * Tipo de acción, puede ser (dependiendo del tipo de acción, se necesitan diferentes datos):
      * Enviar correo
        * Destinatario del correo
        * CC (opcional)
        * CCO (opcional)
        * Asunto
        * Contenido
        * Archivos adjunto (separados por coma, si son mas de uno) (opcional)
      * Consultar Webservice (servicio del tipo REST, recibe la respuesta en formato JSON)
        * URL
      * Generar Variable
        * Nombre de variable
        * Expresión a evaluar

**Post-condición**  Se crea una acción para el proceso actual

**Propósito	**  Crear una acción para el proceso actual

**Resumen	**  Permite crea una acción para el proceso actual. Una acción es un procedimiento que necesita hacer el proceso en algún Evento

 | Paso                      | Acción del Actor                                                               | Paso | Respuesta del Sistema  |                                                                                                                                                                           
 | ----                      | -----------------                                                               | ---- | ------------------------                                                                                                                                                                           
 | 1.                        | Presiona el botón “Nuevo”                                                  | 2.   | Valida que el usuario tenga permisos para crear una acción en el proceso actual                                                                                                                    | 
 |                           |                                                                                 | 3.   | Dependiendo del tipo de acción que se desee crear, despliega un formulario para cada caso                                                                                                          | 
 | 4.                        | Ingresa los datos de la nueva acción dependiendo del tipo seleccionado         | 5.   | Valida que se ingresen todos los campos obligatorios y que los datos sean válidos, luego guarda la acción asociándola al proceso actual, finalmente redirecciona a la página de listar acciones | 
 | Cursos alternativos  ||||
 |                           |                                                                                 | 2.1  | Si el usuario tiene distinto ID de cuenta que el proceso, se retorna un mensaje explicativo al usuario                                                                                              | 
 | 4.1                       | No se ingresan todos los campos obligatorios o se ingresa algún dato inválido | 5.1  | Muetra un mensaje indicando el problema al usuario                                                                                                                                                  | 

