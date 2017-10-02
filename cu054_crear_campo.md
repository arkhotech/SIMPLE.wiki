---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU054 - CREAR CAMPO

**Caso de Uso	**  Crear Campo CU054

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Modificar Formulario ([CU050](cu050_modificar_formulario))

**Reglas de Negocio**

*  Los datos se insertan en la tabla "campo"

*  Un Campo puede pertenecer a un Formulario

*  Un Campo puede pertenecer a un Documento

*  Un Campo puede pertenecer a un Reporte

*  Existen los siguientes tipos de campo:
    * Título
    * Subtítulo
    * Párrafo
    * Documento
    * TextBox
    * TextArea
    * Select
    * Radio
    * CheckBox
    * File
    * Date
    * Grilla
    * Agenda
    * Instituciones
    * Paises
    * Comunas
    * Monedas
    * JavaScript

*  Cada campo se traduce en un componente de HTML que se muestra al usuario en el FrontEnd
    

**Post-condición**  Se agrega un campo al formulario que se está editando

**Propósito	**  Agregar un campo al formulario que se está editando

**Resumen	**  Permite agregar un campo al formulario que se está editando. Cada campo se traduce en un componente de HTML que se muestra al usuario en el FrontEnd

 | Paso                                                                                                                                                                                           | Acción del Actor                                                | Paso | Respuesta del Sistema                                                                     | 
 | ----                                                                                                                                                                                           | -----------------                                                | ---- | ---------------------                                                                     | 
 | 1.                                                                                                                                                                                             | Pincha en el campo de la barra de herramientas que desea agregar | 2.   | Despliega una ventana que pide los datos que necesita el campo seleccionado               | 
 | 3.                                                                                                                                                                                             | Ingresa los valores necesarios y pincha el botón "Guardar"      | 4.   | Guarda los datos del campos y lo despliega el campo al final del diseñador de formulario | 
 | Cursos alternativos                                                                                                                                                                       ||||
 | 3.1                                                                                                                                                                                            | Pincha el botón "Cerrar"                                        | 4.1  | Se cancela la creación y se cierra la ventana                                            | 

