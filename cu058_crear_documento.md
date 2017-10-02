---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU055 - CREAR DOCUMENTO

**Caso de Uso	**  Crear Documento CU055

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Documentos ([CU057](cu057_obtener_documentos))

**Reglas de Negocio**

*  Los datos se insertan en la tabla "documento"

*  Un Documento pertenece a un Proceso

*  Un Documento podría ser usado en uno o mas Campos

*  Un Documento podría tener una Firma Electrónica Avanzada HSM

*  Se debe ingresar los siguientes datos:
    * Nombre
    * Tipo de documento, puede ser:
      * En blanco: Es el tipo de documento más básico el cual posee un único campo de edición (contenido)
      * Certificado: Corresponde a documentos con un formato pre-establecido para elaboración de certificados, ya sea con firma electrónica simple o avanzada.
    * Título del certificado
    * Subtítulo del certificado
    * Servicio que emite el documento
    * URI de la página web del servicio
    * Logo del servicio (imagen) (opcional)
    * Timbre del servicio (imagen) (opcional)
    * Nombre de la persona que firma el documento (opcional)
    * Cargo de la persona que firma el documento (opcional)
    * Servicio al que pertenece la persona que firma (opcional)
    * Imagen con al firma de la persona (opcional)
    * Cantidad de días de validez (vacío para validez infinita y 0 para no mostrar la validez)
    * Indicar si los días de validez incluyen solo días hábiles
    * Tamaño de la Página (carta u oficio)
    * Contenido del documento en formato HTML junto con expresiones SIMPLE
    * Si la cuenta tiene configurada previamente algún tipo de Firma electrónica avanzada HSM (tabla hsm_configuracion) se podrá indicar que tipo de firma HSM usar

**Post-condición**  Se crea un documento para el proceso actual

**Propósito	**  Crear un documento para el proceso actual

**Resumen	**  Permite crea un documento para el proceso actual

