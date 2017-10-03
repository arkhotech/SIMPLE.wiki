---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
<table>

<tbody>

<tr>

<td>Caption</td>

<td>accion</td>

</tr>

</tbody>

</table>

# Acción
### General Info
|Caption|accion|
|---|---|

### Entity properties
|Table Type|InnoDB|
|---|---|
|Character Set|utf8|
|Row Format|Default|

### Attributes
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|---|---|---|---|---|---|---|---|---|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre de la acción|
|tipo|Varchar(32)|YES|NO|NO|Tipo de acción: "enviar_correo", "webservice" o "variable"|
|extra|Text|NO|NO|NO|Guarda los datos ingresados en el formulario, independiente del tipo de acción escogida|
|FK|proceso_id|Int(10)|YES|NO|NO|Identificador del proceso al cual pertenece la acción|

### Keys
|Key Type|Constraint Name|Attributes|
|---|---|---|
|PK|PK_accion|id|

### Indexes
|Index Name|Attributes|Unique|Descending|Clustered|
|---|---|---|---|---|
|fk_trigger_proceso1|proceso_id|NO|||

### Comments
|Almacena las acciones que puede realizar un Proceso en algun Evento|
|--|

# Acontecimiento
### General info
|Caption|acontecimiento|
|---|---|

|Table Type|InnoDB|
|Character Set|latin1|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|estado|Tinyint(1)|YES|NO|NO|Si esta disponible el acontecimiento|
|FK|evento_externo_id|Int(10)|YES|NO|NO|Identificador del evento externo|
|FK|etapa_id|Int(10)|YES|NO|NO|Identificador de la etapa a la que corresponde el acontecimiento|
|Key Type|Constraint Name|Attributes|
|PK|PK_acontecimiento|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|ac_evento_externo_foreign_key|evento_externo_id|NO|
|ac_etapa_foreign_key|etapa_id|NO|
|Evento que utiliza un servicio externo|
|Caption|auditoria_operaciones|
|Table Type|InnoDB|
|Character Set|latin1|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|fecha|Datetime|YES|NO|NO|Fecha y hora exacta en que se realiza la acción|
|motivo|Varchar(512)|YES|NO|NO|Motivo de la modificación ingresada por el usuario|
|detalles|Text|YES|NO|NO|Datos cambiados en la acción en formato JSON|
|operacion|Varchar(128)|NO|NO|NO|NULL|Acción realizada|
|usuario|Varchar(390)|YES|NO|NO|Datos el usuario que realiza la acción|
|proceso|Varchar(128)|YES|NO|NO|Identificador del proceso en donde se realiza la acción|
|FK|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta en donde se realiza la acción|
|Key Type|Constraint Name|Attributes|
|PK|PK_auditoria_operaciones|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_cuenta|cuenta_id|NO|
|Almacena las acciones auditadas en el sistema|
|Caption|campo|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|Identificador del campo|
|nombre|Varchar(32)|YES|NO|NO|Nombre del campo|
|readonly|Tinyint(1)|YES|NO|NO|'0'|Si es de  solo lectura (solo lo tiene los que permiten ingresar datos)|
|valor_default|Text|YES|NO|NO|Valor por defecto que tendrá el campo|
|posicion|Int(10)|YES|NO|NO|Posición con  respecto al eje X, no existe posicion en el eje Y (solo un campo por posición)|
|tipo|Varchar(32)|YES|NO|NO|Tipo de campo|
|FK|formulario_id|Int(10)|YES|NO|NO|Identificador del formulario al que pertenece el campo|
|etiqueta|Text|YES|NO|NO|Descripción o texto que mostrará el campo|
|ayuda|Text|YES|NO|NO|Texto que entrega mas información con respecto al campo, la información se despliega baja el campo|
|validacion|Varchar(128)|YES|NO|NO|Reglas de validación del campo en un arreglo|
|dependiente_tipo|Enum(string', 'regex')|NO|NO|NO|'string'|Si el valor del campo se comparara con un valor "string" o una expresión regular "regex"|
|dependiente_campo|Varchar(64)|NO|NO|NO|NULL|Si depende del valor de otro campo|
|dependiente_valor|Varchar(256)|NO|NO|NO|NULL|Valor que debe tener el campo dependiente|
|datos|Text|NO|NO|NO|Guarda los datos ingresados en el campo|
|FK|documento_id|Int(10)|NO|NO|NO|Identificador de un documento previamente diseñado en el proceso, el cual será descargado al hacer clic sobre el campo (solo lo utiliza el campo de tipo "Documento")|
|extra|Text|NO|NO|NO|Guarda información adicional que se requiera guardar del campo|
|dependiente_relacion|Enum(==','!=')|NO|NO|NO|'=='|Operador que comparará la dependencia, puede ser "=" o "!="|
|agenda_campo|Bigint(20)|NO|NO|NO|NULL|Identificador de la agenda|
|Key Type|Constraint Name|Attributes|
|PK|PK_campo|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_campo_formulario1|formulario_id|NO|
|fk_campo_documento1|documento_id|NO|
|Contiene la informacíon de un campo de un formulario o documento|
|Caption|conexion|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|FK|tarea_id_origen|Int(10)|YES|NO|NO|Identificador de la tarea origen|
|FK|tarea_id_destino|Int(10)|NO|NO|NO|Identificador de la tarea destino|
|tipo|Enum(secuencial', 'evaluacion', 'paralelo', 'paralelo_evaluacion', 'union')|YES|NO|NO|Tipo de conexión: 'secuencial', 'evaluacion', 'paralelo', 'paralelo_evaluacion' y 'union'|
|regla|Varchar(256)|YES|NO|NO|Regla que se debe cumplir para que llegue a la tarea destino|
|Key Type|Constraint Name|Attributes|
|PK|PK_conexion|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|tarea_origen_destino|tarea_id_origen, tarea_id_destino|YES|
|fk_ruta_tarea|tarea_id_origen|NO|
|fk_ruta_tarea1|tarea_id_destino|NO|
|Une a dos tareas|
|Caption|config|
|Table Type|InnoDB|
|Character Set|latin1|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|idpar|Int(10)|YES|NO|NO|Identificador que indica el tipo de configuración|
|endpoint|Varchar(50)|YES|NO|NO|Texto que indica el tipo de configuración|
|nombre|Varchar(50)|YES|NO|NO|Nombre del parámetro|
|nombre_visible|Varchar(50)|NO|NO|NO|NULL|Nombre de la configuración que se muestra al usuario|
|cuenta_id|Int(10)|NO|NO|NO|NULL|Identificador de la cuenta a la que pertenece la configuración|
|Key Type|Constraint Name|Attributes|
|PK|PK_config|id|
|Configuración de temas generales de la cuenta|
|Caption|config_general|
|Table Type|InnoDB|
|Character Set|latin1|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|componente|Varchar(45)|YES|NO|NO|Componente que usará con configuración|
|PK|cuenta|Int(2)|YES|NO|NO|Contador de la configuración|
|PK|llave|Varchar(80)|YES|NO|NO|Clave del datos de configuración|
|valor|Varchar(256)|NO|NO|NO|NULL|Datos de configuración de la llave|
|Key Type|Constraint Name|Attributes|
|PK|PK_config_general|componente, cuenta, llave|
|Configuración de temas generales de SIMPLE|
|Caption|cuenta|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre de la cuenta, será subdominio de simple|
|nombre_largo|Varchar(256)|YES|NO|NO|Título que se mostrará en el sitio que se mostrará al usuario frontend|
|mensaje|Text|YES|NO|NO|Mensaje de bienvenida del sitio que se mostrará al usuario frontend|
|logo|Varchar(128)|NO|NO|NO|NULL|Logo de la cuenta|
|api_token|Varchar(32)|YES|NO|NO|Token de comunicación con ClaveUnica|
|descarga_masiva|Tinyint(1)|YES|NO|NO|'1'|Indica si se puede descargar la cuenta o partes de ella|
|client_id|Varchar(64)|NO|NO|NO|NULL|Identificador de la cuenta en ClaveUnica|
|client_secret|Varchar(64)|NO|NO|NO|NULL|Identificador secreto de la cuenta en ClaveUnica|
|Key Type|Constraint Name|Attributes|
|PK|PK_cuenta|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|nombre|nombre|YES|
|Configuración de una cuenta (manager)|
|Caption|cuenta_has_config|
|Table Type|InnoDB|
|Character Set|latin1|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|idpar|Int(10)|YES|NO|NO|Identificador que indica el tipo de configuración | 1=plantillas, 2=modelador|
|config_id|Int(10)|YES|NO|NO|Identificador del dato configurado|
|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta a la que pertenece la configuración|
|Contiene configuraciones genericas de una cuenta, como, la plantilla o el modelador que usa|
|Caption|dato_seguimiento|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre del seguimiento|
|valor|Mediumtext|YES|NO|NO|Datos a los que se le realiza seguimiento|
|FK|etapa_id|Int(10)|YES|NO|NO|Identificador de la etapa a la que corresponde el seguimiento|
|Key Type|Constraint Name|Attributes|
|PK|PK_dato_seguimiento|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|nombre_etapa|nombre, etapa_id|YES|
|fk_dato_seguimiento_etapa1|etapa_id|NO|
|Datos de auditoria que contiene los cambios realizados a una Etapa|
|Caption|documento|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|tipo|Enum(blanco', 'certificado')|YES|NO|NO|'blanco'|Tipo de documento: blanco o certificado|
|nombre|Varchar(128)|YES|NO|NO|Nombre del documento|
|contenido|Text|YES|NO|NO|Contenido del documento en formato HTML junto con expresiones SIMPLE|
|servicio|Varchar(128)|YES|NO|NO|Servicio que emite el documento|
|servicio_url|Varchar(128)|YES|NO|NO|URI de la pagina web del servicio|
|logo|Varchar(256)|YES|NO|NO|Logo del servicio (ubicación del archivo subido)|
|timbre|Varchar(256)|YES|NO|NO|Timbre del servicio (ubicación del archivo subido)|
|firmador_nombre|Varchar(128)|YES|NO|NO|Nombre de la persona que firma el documento|
|firmador_cargo|Varchar(128)|YES|NO|NO|Cargo de la persona que firma el documento|
|firmador_servicio|Varchar(128)|YES|NO|NO|Servicio al que pertenece la persona que firma|
|firmador_imagen|Varchar(256)|YES|NO|NO|Imagen con al firma de la persona (ubicación del archivo subido)|
|validez|Int(10)|NO|NO|NO|NULL|Cantidad de días de validez (Dejar en blanco para periodo ilimitado, 0 para no mostrar validez)|
|FK|hsm_configuracion_id|Int(10)|NO|NO|NO|Identificador de la firma eletronica avanzada que se utilizará|
|FK|proceso_id|Int(10)|YES|NO|NO|Identificador del proceso al que pertenece el documento|
|subtitulo|Varchar(128)|YES|NO|NO|Subtítulo del certificado|
|titulo|Varchar(128)|YES|NO|NO|Título del certificado|
|validez_habiles|Tinyint(1)|YES|NO|NO|Indicar si los días de validez incluyen solo días hábiles|
|tamano|Enum(letter', 'legal')|NO|NO|NO|'letter'|Tamaño de la página: carta u oficio|
|Key Type|Constraint Name|Attributes|
|PK|PK_documento|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_documento_proceso1|proceso_id|NO|
|hsm_configuracion_id|hsm_configuracion_id|NO|
|Documento que se muestra al usuario|
|Caption|etapa|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|FK|tarea_id|Int(10)|YES|NO|NO|Identificador de la tarea a la cual pertenece la etapa|
|FK|usuario_id|Int(10)|NO|NO|NO|Usuario que realiza la etapa|
|pendiente|Tinyint(1)|YES|NO|NO|Indica si la etapa esta pendiente|
|FK|etapa_ancestro_split_id|Int(10)|NO|NO|NO|
|vencimiento_at|Date|NO|NO|NO|NULL|Indica la fecha de vencimiento de la etapa|
|created_at|Datetime|NO|NO|NO|NULL|Indica la fecha de creación de la etapa|
|updated_at|Datetime|NO|NO|NO|NULL|Indica la fecha de la última modificación realizada a la etapa|
|ended_at|Datetime|NO|NO|NO|NULL|Indica la fecha en que se finalizó la etapa|
|FK|tramite_id|Int(10)|YES|NO|NO|Identificador del trámite al cual pertenece la etapa|
|Key Type|Constraint Name|Attributes|
|PK|PK_etapa|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_etapa_tarea1|tarea_id|NO|
|fk_etapa_usuario1|usuario_id|NO|
|fk_etapa_tramite1|tramite_id|NO|
|etapa_ancestro_split_id|etapa_ancestro_split_id|NO|
|Contiene las etapas de un trámite|
|Caption|evento|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|regla|Varchar(512)|YES|NO|NO|Condición que debe ocurrir para que se ejecute el evento|
|instante|Enum(antes', 'despues')|YES|NO|NO|Indica cuando se realiza la acción: 'antes' o 'despues' de hacer la tarea|
|FK|tarea_id|Int(10)|YES|NO|NO|Identificador de la tarea a la que pertenece el evento|
|FK|accion_id|Int(10)|YES|NO|NO|Identificador de la acción que se ejecutará en el evento|
|FK|paso_id|Int(10)|NO|NO|NO|Identificador del paso en que ejecutará el evento|
|FK|evento_externo_id|Int(10)|NO|NO|NO|Identificador del evento externo, si es que existiera|
|Key Type|Constraint Name|Attributes|
|PK|PK_evento|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_evento_tarea1|tarea_id|NO|
|fk_evento_accion1|accion_id|NO|
|paso_id|paso_id|NO|
|fke_evento_externo_foreign_key|evento_externo_id|NO|
|Configuración de algun servicio que se desea ejecutar|
|Caption|evento_externo|
|Table Type|InnoDB|
|Character Set|latin1|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre del evento|
|metodo|Enum(GET', 'POST', 'PUT')|NO|NO|NO|NULL|Método del servicio al que debe consultar|
|url|Varchar(256)|YES|NO|NO|URI del servicio a la que debe consultar|
|mensaje|Text|YES|NO|NO|Mensaje que enviará al servicio|
|regla|Text|YES|NO|NO|Regla de negocio que debe ser verdad para que se pueda ejecutar el servicio|
|FK|tarea_id|Int(10)|YES|NO|NO|Identificador de la tarea que utiliza el servicio|
|opciones|Text|NO|NO|NO|Propiedades que se enviarán al servicio|
|Key Type|Constraint Name|Attributes|
|PK|PK_evento_externo|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|eetarea_foreign_key|tarea_id|NO|
|Configuración de algun servicio externo que se desea ejecutar|
|Caption|feriado|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|fecha|Date|YES|NO|NO|Fecha del dia que es feriado|
|Key Type|Constraint Name|Attributes|
|PK|PK_feriado|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fecha_UNIQUE|fecha|YES|
|Indica los dias que son feriados|
|Caption|file|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|filename|Varchar(255)|YES|NO|NO|Nombre del archivo|
|tipo|Enum(dato', 'documento')|YES|NO|NO|Tipo de archivo: 'dato' o 'documento'|
|llave|Varchar(12)|YES|NO|NO|Clave para ver el documento|
|llave_copia|Varchar(40)|NO|NO|NO|NULL|Clave para obtener la copia del documento|
|llave_firma|Varchar(12)|NO|NO|NO|NULL|Clave para poder firmar con token el documento|
|validez|Int(10)|NO|NO|NO|NULL|Indica los dias de validez que tiene el archivo|
|FK|tramite_id|Int(10)|YES|NO|NO|Identificador del trámite al cual pertenece el archivo|
|created_at|Datetime|NO|NO|NO|NULL|Fecha de creación del archivo|
|updated_at|Datetime|NO|NO|NO|NULL|Fecha de la última actualización del archivo|
|validez_habiles|Tinyint(1)|YES|NO|NO|Indica si los dias de validez del archivo incluye solo a dias habiles o no|
|Key Type|Constraint Name|Attributes|
|PK|PK_file|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|filename_tipo|filename, tipo|YES|
|fk_file_tramite1|tramite_id|NO|
|Almacena los datos de todos los archivos que se suben a la cuenta|
|Caption|formulario|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre del fomulario|
|FK|proceso_id|Int(10)|YES|NO|NO|Identificador del proceso al cual pertenece|
|Key Type|Constraint Name|Attributes|
|PK|PK_formulario|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_formulario_proceso1|proceso_id|NO|
|Formulario web que se muestra al usuario para que ingrese datos|
|Caption|grupo_usuarios|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|Identificador del grupo|
|nombre|Varchar(128)|YES|NO|NO|Nombre del grupo|
|FK|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta|
|Key Type|Constraint Name|Attributes|
|PK|PK_grupo_usuarios|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|grupo_usuarios_UNIQUE|cuenta_id, nombre|YES|
|fk_grupo_usuarios_cuenta1|cuenta_id|NO|
|Contiene a los grupos de usuarios|
|Caption|grupo_usuarios_has_usuario|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PFK|grupo_usuarios_id|Int(10)|YES|NO|NO|Identificador del grupo de usuarios|
|PFK|usuario_id|Int(10)|YES|NO|NO|Identificador del usuario|
|Key Type|Constraint Name|Attributes|
|PK|PK_grupo_usuarios_has_usuario|grupo_usuarios_id, usuario_id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_grupo_usuarios_has_usuario_usuario1|usuario_id|NO|
|fk_grupo_usuarios_has_usuario_grupo_usuarios1|grupo_usuarios_id|NO|
|Contiene a los usuarios que pertenecen a un grupo de usuario|
|Caption|hsm_configuracion|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre del la firma eletrónica avanzada HSM|
|FK|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta a la que pertenece la configuración de firma electrónica avanzada|
|Key Type|Constraint Name|Attributes|
|PK|PK_hsm_configuracion|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|nombre_UNIQUE|nombre|YES|
|fk_hsm_configuracion_cuenta1|cuenta_id|NO|
|Contiene las Firmas Electronicas Avanzadas de un documento|
|Caption|migration_version|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|version|Int(11)|NO|NO|NO|NULL|Etapa ancestro que provocó la separación del flujo. (Sirve para calcular cuando se puede hacer la union del flujo)|
|Contiene las versiones de los fuentes de SIMPLE|
|Caption|paso|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|orden|Int(10)|YES|NO|NO|Orden en que se ejecutará el paso|
|modo|Enum(edicion', 'visualizacion')|YES|NO|NO|Como se accederá al formulario: 'edicion' o 'visualizacion'|
|regla|Varchar(512)|YES|NO|NO|La condicion que se debe cumplir para que se ejecute el paso|
|FK|formulario_id|Int(10)|YES|NO|NO|Identificador de formulario que se utilizará|
|FK|tarea_id|Int(10)|YES|NO|NO|Identificador de la tarea a la que pertence el paso|
|Key Type|Constraint Name|Attributes|
|PK|PK_paso|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_paso_formulario1|formulario_id|NO|
|fk_paso_tarea1|tarea_id|NO|
|Contiene los pasos de una etapa|
|Caption|proceso|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre del proceso|
|width|Varchar(8)|YES|NO|NO|'100%'|Ancho del diagrama de proceso|
|height|Varchar(8)|YES|NO|NO|'800px'|Alto del diagrama de proceso|
|FK|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta a la que pertenece el proceso|
|proc_cont|Int(10)|YES|NO|NO|Contador de trámites inicados por proceso|
|Key Type|Constraint Name|Attributes|
|PK|PK_proceso|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_proceso_cuenta1|cuenta_id|NO|
|Configuración de un proceso (backend) que tiene una cuenta|
|Caption|reporte|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|nombre|Varchar(128)|YES|NO|NO|Nombre del reporte|
|campos|Text|YES|NO|NO|Campos del reporte almacenados en formato JSON|
|FK|proceso_id|Int(10)|YES|NO|NO|Identificador del proceso al que pertenece el reporte|
|Key Type|Constraint Name|Attributes|
|PK|PK_reporte|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_reporte_proceso1|proceso_id|NO|
|Información para la gestión de cada sitio|
|Caption|tarea|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|identificador|Varchar(32)|YES|NO|NO|Identificacion de la tarea en la hoja de trabajo|
|inicial|Tinyint(1)|YES|NO|NO|'0'|Indica si es una tarea inicial o no|
|nombre|Varchar(128)|YES|NO|NO|Nombre de la tarea|
|posx|Int(10)|YES|NO|NO|'0'|Posición con respecto al eje X en la hoja de trabajo de la tarea|
|posy|Int(10)|YES|NO|NO|'0'|Posición con respecto al eje Y en la hoja de trabajo de la tarea|
|asignacion|Enum(ciclica', 'manual', 'autoservicio', 'usuario')|YES|NO|NO|'ciclica'|Modo de asignación: 'ciclica','manual','autoservicio','usuario'|
|asignacion_usuario|Varchar(128)|NO|NO|NO|NULL|ID de usuario al que se le va a asignar en caso que modo de asignacion sea 'usuario'|
|asignacion_notificar|Tinyint(1)|YES|NO|NO|'0'|Indica si se le debe notificar via email al usuario que se le asigna esta tarea|
|FK|proceso_id|Int(10)|YES|NO|NO|Identificador del proceso al que pertenece la tarea|
|almacenar_usuario|Tinyint(1)|YES|NO|NO|'0'|Se almacena el usuario o no|
|almacenar_usuario_variable|Varchar(128)|NO|NO|NO|NULL|Nombre de la variable con que se debe almacenar|
|acceso_modo|Enum(grupos_usuarios', 'publico', 'registrados', 'claveunica')|YES|NO|NO|'grupos_usuarios'|Quienes pueden acceder: grupos_usuarios, publico o registrados|
|activacion|Enum(si', 'no', 'entre_fechas')|YES|NO|NO|'si'|Inidica cuando está activa la tarea: 'si','no','entre_fechas'|
|activacion_inicio|Date|NO|NO|NO|NULL|Si es que la activacion es entre_fechas, esta seria la fecha de inicio|
|activacion_fin|Date|NO|NO|NO|NULL|Si es que la activacion es entre_fechas, esta seria la fecha de fin|
|vencimiento|Tinyint(1)|YES|NO|NO|'0'|Indica si tiene vencimiento o no|
|vencimiento_valor|Int(10)|YES|NO|NO|'5'|Entero que indica el valor del vencimiento|
|vencimiento_unidad|Enum(D','W','M','Y')|YES|NO|NO|Texto que indica la unidad del vencimiento. Ej: days, weeks, months, etc.|
|vencimiento_habiles|Tinyint(1)|YES|NO|NO|'0'|Si solo se deben considera dias habiles para el vencimiento|
|vencimiento_notificar|Tinyint(1)|YES|NO|NO|'0'|Indica si se debe notificar en caso de que se acerque la fecha de vencimiento|
|vencimiento_notificar_email|Varchar(255)|YES|NO|NO|Indica desde cuantos dias de anticipacion se debe notificar la fecha de vencimiento|
|vencimiento_notificar_dias|Int(10)|YES|NO|NO|'1'|Cual es el email donde se debe notificar|
|grupos_usuarios|Text|NO|NO|NO|En caso que el modo de acceso sea grupos_usuarios, aqui se listan separados por coma los grupos.|
|paso_confirmacion|Tinyint(1)|YES|NO|NO|'1'|Boolean que indica si se debe incorporar una última pantalla de confirmación antes de avanzar la tarea|
|previsualizacion|Text|YES|NO|NO|Texto de previsualizacion de la tarea al aparecer en las bandejas de entrada|
|externa|Tinyint(1)|YES|NO|NO|'0'|Indica si la tarea es externa para que pueda ejecutar servicios|
|Key Type|Constraint Name|Attributes|
|PK|PK_tarea|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|identificador_proceso|identificador, proceso_id|YES|
|fk_tarea_proceso1|proceso_id|NO|
|Tareas que tiene un proceso|
|Caption|tarea_has_grupo_usuarios|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PFK|tarea_id|Int(10)|YES|NO|NO|Identificador de la tarea que se asocia al grupo de usuarios|
|PFK|grupo_usuarios_id|Int(10)|YES|NO|NO|Identificador del grupo de usuarios|
|Key Type|Constraint Name|Attributes|
|PK|PK_tarea_has_grupo_usuarios|tarea_id, grupo_usuarios_id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_tarea_has_grupo_usuarios_grupo_usuarios1|grupo_usuarios_id|NO|
|fk_tarea_has_grupo_usuarios_tarea1|tarea_id|NO|
|Une una tarea a un grupo de usuarios|
|Caption|tramite|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|FK|proceso_id|Int(10)|YES|NO|NO|Identificador del proceso al que pertenece el trámite|
|pendiente|Tinyint(1)|YES|NO|NO|Indica si el trámite ya se realizó o no|
|created_at|Datetime|NO|NO|NO|NULL|Fecha de Inicio del Trámite|
|updated_at|Datetime|NO|NO|NO|NULL|Fecha de Modificación del Trámite|
|ended_at|Datetime|NO|NO|NO|NULL|Fecha de Finalización del Trámite|
|tramite_proc_cont|Int(10)|YES|NO|NO|Dias vencidos de etapas actuales del Trámite|
|Key Type|Constraint Name|Attributes|
|PK|PK_tramite|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_tramite_proceso1|proceso_id|NO|
|Datos que relleno un usuario de un proceso|
|Caption|usuario|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|usuario|Varchar(128)|YES|NO|NO|username|
|password|Varchar(256)|NO|NO|NO|NULL|Contraseña del usuario (encriptada)|
|rut|Varchar(16)|NO|NO|NO|NULL|RUN de la persona|
|nombres|Varchar(128)|NO|NO|NO|NULL|Nombres|
|apellido_paterno|Varchar(128)|NO|NO|NO|NULL|Apellido paterno|
|apellido_materno|Varchar(128)|NO|NO|NO|NULL|Apellido materno|
|email|Varchar(255)|NO|NO|NO|NULL|Correo electrónico del usuario|
|registrado|Tinyint(1)|YES|NO|NO|'1'|Indica si el usuario está  registrado completamente|
|vacaciones|Tinyint(1)|YES|NO|NO|'0'|Indica si el usuario está  disponible o no|
|FK|cuenta_id|Int(10)|NO|NO|NO|Identificador de la cuenta a la que pertenece el usuario|
|salt|Varchar(32)|YES|NO|NO|Contiene 32 caracteres alfanuméricos generados aleatoriamente, para agregar mayor complejidad a la contraseña|
|open_id|Tinyint(1)|YES|NO|NO|'0'|Indica si la creacion del usuario se realizó a traves de ClaveUnica|
|reset_token|Varchar(40)|NO|NO|NO|NULL|Token que se envia al usuario cuando quiere reestablecer su contraseña, contiene 16 caracteres alfanuméricos aleatorios|
|created_at|Datetime|NO|NO|NO|NULL|fecha de creacion|
|updated_at|Datetime|NO|NO|NO|NULL|fecha de ultima modificacion|
|Key Type|Constraint Name|Attributes|
|PK|PK_usuario|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|usuario_UNIQUE|usuario, open_id|YES|
|fk_usuario_cuenta1|cuenta_id|NO|
|email_idx|email, open_id|NO|
|rut_idx|rut|NO|
|Contiene los usuarios que tienen acceso al modulo FrontEnd|
|Caption|usuario_backend|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|email|Varchar(128)|YES|NO|NO|Correo electrónico del usuario, utilizado como usuario de autenticación|
|password|Varchar(255)|YES|NO|NO|Contraseña del usuario (encriptada)|
|nombre|Varchar(128)|YES|NO|NO|Nombre de usuario|
|apellidos|Varchar(128)|YES|NO|NO|Apellidos del usuario|
|rol|Varchar(150)|NO|NO|NO|NULL|Almacena los roles (nombre) separados por coma (,)|
|salt|Varchar(32)|YES|NO|NO|Contiene 32 caracteres alfanuméricos generados aleatoriamente, que se agregan a la contraseña para agregar mayor complejidad a esta|
|reset_token|Varchar(40)|NO|NO|NO|NULL|Token que se envia al usuario cuando quiere reestablecer su contraseña, contiene 16 caracteres alfanuméricos aleatorios|
|FK|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta a la que pertenece el usuario|
|procesos|Varchar(150)|NO|NO|NO|NULL|Almacena los procesos (id) separados por coma (,) sobre lo|
|Key Type|Constraint Name|Attributes|
|PK|PK_usuario_backend|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_usuario_backend_cuenta1|cuenta_id|NO|
|Contiene los usuarios que tienen acceso al modulo BackEnd|
|Caption|usuario_manager|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla|
|usuario|Varchar(128)|YES|NO|NO|Nombre de usuario de autenticación|
|password|Varchar(255)|YES|NO|NO|Contraseña del usuario (encriptada)|
|nombre|Varchar(128)|YES|NO|NO|Nombre de usuario|
|apellidos|Varchar(128)|YES|NO|NO|Apellidos del usuario|
|salt|Varchar(32)|YES|NO|NO|Contiene 32 caracteres alfanuméricos generados aleatoriamente, para agregar mayor complejidad a la contraseña|
|Key Type|Constraint Name|Attributes|
|PK|PK_usuario_manager|id|
|Contiene los usuarios que tienen acceso al modulo Manager|
|Caption|widget|
|Table Type|InnoDB|
|Character Set|utf8|
|Row Format|Default|
|Key|Attribute Name|Domain|Data Type|Not Null|Unique|Check|Default|Comments|
|PK|id|Int(10)|YES|NO|NO|PK de la tabla (correlativo)|
|tipo|Varchar(32)|YES|NO|NO|Tipo de widget|
|nombre|Varchar(128)|YES|NO|NO|Nombre del widget|
|posicion|Int(10)|YES|NO|NO|Posición en que se mostrará el widget|
|config|Text|NO|NO|NO|Datos de configuración del widget|
|FK|cuenta_id|Int(10)|YES|NO|NO|Identificador de la cuenta a la que pertenece|
|Key Type|Constraint Name|Attributes|
|PK|PK_widget|id|
|Index Name|Attributes|Unique|Descending|Clustered|
|fk_widget_cuenta1|cuenta_id|NO|
|Contiene la configuración de ciertos artefactos que muestran informacion de una cuenta|

