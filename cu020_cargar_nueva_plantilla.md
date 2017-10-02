---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU020 - CARGAR NUEVA PLANTILLA

**Caso de Uso	**  Cargar Nueva Plantilla CU020

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el rol "super"

*  El actor debe obtener las plantillas (CU019)

**Reglas de Negocio**

*  Se debe ingresar el nombre de la plantilla y un archivo en formato ZIP

*  El archivo en formato ZIP contiene una imagen de vista previa de la plantilla y el archivo PHP con la estructura de como se mostrarán los datos

*  Los datos son guardados en la tabla "Config" con endpoint "plantilla" e idpar "1"

*  El archivo PHP queda almacenado en el direcotrio "application/views/themes/`<id_cuenta>`/`<nombre_archivo>`/template.php"

*  La imagen con la vista previa queda almacenada en el directorio "uploads/themes/`<id_cuenta>`/`<nombre_archivo>`/preview.png"

**Post-condición**  

**Propósito	**  

**Resumen	**  Cargar una nueva plantilla para que se muestren los datos de otro forma al usuario final (frontend)

 | Paso                      | Acción del Actor                                                                     | Paso | Respuesta del Sistema  |                                                                                                                                   
 | ----                      | -----------------                                                                     | ---- | ------------------------                                                                                                                                   
 | 1.                        | Pincha el botón "Nueva Plantilla"                                                    | 2.   | Despliega un formulario que permite ingresar el nombre de la plantilla y  el archivo en formato ZIP que contiene el archivo PHP y la imagen de vista previa | 
 | 3.                        | Ingresa el nombre de la plantilla, carga el archivo ZIPy presiona el botón "Guardar" | 4.   | Valida que se ingresen los datos obligatorios                                                                                                               | 
 |                           |                                                                                       | 5.   | Valida que el archivo que contiene la definición de la plantilla sea formato ZIP                                                                           | 
 |                           |                                                                                       | 6.   | Guarda los cambios en base de datos. Almacena los archivos los directorios establecidos y finalmente redirecciona a la página de Seleccionar Plantillas    | 
 | Cursos alternativos  ||||
 |                           |                                                                                       | 4.1  | Si no se ingresan todos los campos obligatorios, retorna un mensaje explicativo al usuario                                                                  | 
 |                           |                                                                                       | 5.1  | Si el archivo no es en formato ZIP, retorna un mensaje explicativo al usuario                                                                               | 

