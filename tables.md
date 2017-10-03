
# Accion

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>accion</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de la acción</td>
  </tr>
  <tr>
    <td></td>
    <td>tipo</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Tipo de acción: &quot;enviar_correo&quot;, &quot;webservice&quot; o &quot;variable&quot;</td>
  </tr>
  <tr>
    <td></td>
    <td>extra</td>
    <td></td>
    <td>Text</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Guarda los datos ingresados en el formulario, independiente del tipo de acción escogida</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>proceso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso al cual pertenece la acción</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_accion</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_trigger_proceso1</td>
    <td>proceso_id</td>
    <td>NO</td>
    <td></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Almacena las acciones que puede realizar un Proceso en algun Evento</td>
  </tr>
</table>


# acontecimiento 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>acontecimiento</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>latin1</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>estado</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Si esta disponible el acontecimiento</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>evento_externo_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del evento externo</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>etapa_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la etapa a la que corresponde el acontecimiento</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_acontecimiento</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>ac_evento_externo_foreign_key</td>
    <td>evento_externo_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>ac_etapa_foreign_key</td>
    <td>etapa_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Evento que utiliza un servicio externo</td>
  </tr>
</table>


# auditoria_operaciones 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>auditoria_operaciones</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>latin1</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>fecha</td>
    <td></td>
    <td>Datetime</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Fecha y hora exacta en que se realiza la acción</td>
  </tr>
  <tr>
    <td></td>
    <td>motivo</td>
    <td></td>
    <td>Varchar(512)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Motivo de la modificación ingresada por el usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>detalles</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Datos cambiados en la acción en formato JSON</td>
  </tr>
  <tr>
    <td></td>
    <td>operacion</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Acción realizada</td>
  </tr>
  <tr>
    <td></td>
    <td>usuario</td>
    <td></td>
    <td>Varchar(390)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Datos el usuario que realiza la acción</td>
  </tr>
  <tr>
    <td></td>
    <td>proceso</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso en donde se realiza la acción</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta en donde se realiza la acción</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_auditoria_operaciones</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_cuenta</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Almacena las acciones auditadas en el sistema</td>
  </tr>
</table>


# campo 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>campo</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del campo</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del campo</td>
  </tr>
  <tr>
    <td></td>
    <td>readonly</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Si es de  solo lectura (solo lo tiene los que permiten ingresar datos)</td>
  </tr>
  <tr>
    <td></td>
    <td>valor_default</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Valor por defecto que tendrá el campo</td>
  </tr>
  <tr>
    <td></td>
    <td>posicion</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Posición con  respecto al eje X, no existe posicion en el eje Y (solo un campo por posición)</td>
  </tr>
  <tr>
    <td></td>
    <td>tipo</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Tipo de campo</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>formulario_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del formulario al que pertenece el campo</td>
  </tr>
  <tr>
    <td></td>
    <td>etiqueta</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Descripción o texto que mostrará el campo</td>
  </tr>
  <tr>
    <td></td>
    <td>ayuda</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Texto que entrega mas información con respecto al campo, la información se despliega baja el campo</td>
  </tr>
  <tr>
    <td></td>
    <td>validacion</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Reglas de validación del campo en un arreglo</td>
  </tr>
  <tr>
    <td></td>
    <td>dependiente_tipo</td>
    <td></td>
    <td>Enum(string', 'regex')</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>'string'</td>
    <td>Si el valor del campo se comparara con un valor &quot;string&quot; o una expresión regular &quot;regex&quot;</td>
  </tr>
  <tr>
    <td></td>
    <td>dependiente_campo</td>
    <td></td>
    <td>Varchar(64)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Si depende del valor de otro campo</td>
  </tr>
  <tr>
    <td></td>
    <td>dependiente_valor</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Valor que debe tener el campo dependiente</td>
  </tr>
  <tr>
    <td></td>
    <td>datos</td>
    <td></td>
    <td>Text</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Guarda los datos ingresados en el campo</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>documento_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de un documento previamente diseñado en el proceso, el cual será descargado al hacer clic sobre el campo (solo lo utiliza el campo de tipo &quot;Documento&quot;)</td>
  </tr>
  <tr>
    <td></td>
    <td>extra</td>
    <td></td>
    <td>Text</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Guarda información adicional que se requiera guardar del campo</td>
  </tr>
  <tr>
    <td></td>
    <td>dependiente_relacion</td>
    <td></td>
    <td>Enum(==','!=')</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>'=='</td>
    <td>Operador que comparará la dependencia, puede ser &quot;=&quot; o &quot;!=&quot;</td>
  </tr>
  <tr>
    <td></td>
    <td>agenda_campo</td>
    <td></td>
    <td>Bigint(20)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Identificador de la agenda</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_campo</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_campo_formulario1</td>
    <td>formulario_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_campo_documento1</td>
    <td>documento_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene la informacíon de un campo de un formulario o documento</td>
  </tr>
</table>


# conexion 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>conexion</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tarea_id_origen</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea origen</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tarea_id_destino</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea destino</td>
  </tr>
  <tr>
    <td></td>
    <td>tipo</td>
    <td></td>
    <td>Enum(secuencial', 'evaluacion', 'paralelo', 'paralelo_evaluacion', 'union')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Tipo de conexión: 'secuencial', 'evaluacion', 'paralelo', 'paralelo_evaluacion' y 'union'</td>
  </tr>
  <tr>
    <td></td>
    <td>regla</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Regla que se debe cumplir para que llegue a la tarea destino</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_conexion</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>tarea_origen_destino</td>
    <td>tarea_id_origen, tarea_id_destino</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_ruta_tarea</td>
    <td>tarea_id_origen</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_ruta_tarea1</td>
    <td>tarea_id_destino</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Une a dos tareas</td>
  </tr>
</table>


# config 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>config</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>latin1</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>idpar</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador que indica el tipo de configuración</td>
  </tr>
  <tr>
    <td></td>
    <td>endpoint</td>
    <td></td>
    <td>Varchar(50)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Texto que indica el tipo de configuración</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(50)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del parámetro</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre_visible</td>
    <td></td>
    <td>Varchar(50)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Nombre de la configuración que se muestra al usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Identificador de la cuenta a la que pertenece la configuración</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_config</td>
    <td>id</td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Configuración de temas generales de la cuenta</td>
  </tr>
</table>


# config_general 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>config_general</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>latin1</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>componente</td>
    <td></td>
    <td>Varchar(45)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Componente que usará con configuración</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>cuenta</td>
    <td></td>
    <td>Int(2)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contador de la configuración</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>llave</td>
    <td></td>
    <td>Varchar(80)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Clave del datos de configuración</td>
  </tr>
  <tr>
    <td></td>
    <td>valor</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Datos de configuración de la llave</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_config_general</td>
    <td>componente, cuenta, llave</td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Configuración de temas generales de SIMPLE</td>
  </tr>
</table>


# cuenta 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>cuenta</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de la cuenta, será subdominio de simple</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre_largo</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Título que se mostrará en el sitio que se mostrará al usuario frontend</td>
  </tr>
  <tr>
    <td></td>
    <td>mensaje</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Mensaje de bienvenida del sitio que se mostrará al usuario frontend</td>
  </tr>
  <tr>
    <td></td>
    <td>logo</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Logo de la cuenta</td>
  </tr>
  <tr>
    <td></td>
    <td>api_token</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Token de comunicación con ClaveUnica</td>
  </tr>
  <tr>
    <td></td>
    <td>descarga_masiva</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'1'</td>
    <td>Indica si se puede descargar la cuenta o partes de ella</td>
  </tr>
  <tr>
    <td></td>
    <td>client_id</td>
    <td></td>
    <td>Varchar(64)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Identificador de la cuenta en ClaveUnica</td>
  </tr>
  <tr>
    <td></td>
    <td>client_secret</td>
    <td></td>
    <td>Varchar(64)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Identificador secreto de la cuenta en ClaveUnica</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_cuenta</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>nombre</td>
    <td>nombre</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Configuración de una cuenta (manager)</td>
  </tr>
</table>


# cuenta_has_config 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>cuenta_has_config</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>latin1</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td></td>
    <td>idpar</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador que indica el tipo de configuración | 1=plantillas, 2=modelador</td>
  </tr>
  <tr>
    <td></td>
    <td>config_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del dato configurado</td>
  </tr>
  <tr>
    <td></td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta a la que pertenece la configuración</td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene configuraciones genericas de una cuenta, como, la plantilla o el modelador que usa</td>
  </tr>
</table>


# dato_seguimiento 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>dato_seguimiento</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del seguimiento</td>
  </tr>
  <tr>
    <td></td>
    <td>valor</td>
    <td></td>
    <td>Mediumtext</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Datos a los que se le realiza seguimiento</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>etapa_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la etapa a la que corresponde el seguimiento</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_dato_seguimiento</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>nombre_etapa</td>
    <td>nombre, etapa_id</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_dato_seguimiento_etapa1</td>
    <td>etapa_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Datos de auditoria que contiene los cambios realizados a una Etapa</td>
  </tr>
</table>


# documento 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>documento</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>tipo</td>
    <td></td>
    <td>Enum(blanco', 'certificado')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'blanco'</td>
    <td>Tipo de documento: blanco o certificado</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del documento</td>
  </tr>
  <tr>
    <td></td>
    <td>contenido</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contenido del documento en formato HTML junto con expresiones SIMPLE</td>
  </tr>
  <tr>
    <td></td>
    <td>servicio</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Servicio que emite el documento</td>
  </tr>
  <tr>
    <td></td>
    <td>servicio_url</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>URI de la pagina web del servicio</td>
  </tr>
  <tr>
    <td></td>
    <td>logo</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Logo del servicio (ubicación del archivo subido)</td>
  </tr>
  <tr>
    <td></td>
    <td>timbre</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Timbre del servicio (ubicación del archivo subido)</td>
  </tr>
  <tr>
    <td></td>
    <td>firmador_nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de la persona que firma el documento</td>
  </tr>
  <tr>
    <td></td>
    <td>firmador_cargo</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Cargo de la persona que firma el documento</td>
  </tr>
  <tr>
    <td></td>
    <td>firmador_servicio</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Servicio al que pertenece la persona que firma</td>
  </tr>
  <tr>
    <td></td>
    <td>firmador_imagen</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Imagen con al firma de la persona (ubicación del archivo subido)</td>
  </tr>
  <tr>
    <td></td>
    <td>validez</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Cantidad de días de validez (Dejar en blanco para periodo ilimitado, 0 para no mostrar validez)</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>hsm_configuracion_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la firma eletronica avanzada que se utilizará</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>proceso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso al que pertenece el documento</td>
  </tr>
  <tr>
    <td></td>
    <td>subtitulo</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Subtítulo del certificado</td>
  </tr>
  <tr>
    <td></td>
    <td>titulo</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Título del certificado</td>
  </tr>
  <tr>
    <td></td>
    <td>validez_habiles</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Indicar si los días de validez incluyen solo días hábiles</td>
  </tr>
  <tr>
    <td></td>
    <td>tamano</td>
    <td></td>
    <td>Enum(letter', 'legal')</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>'letter'</td>
    <td>Tamaño de la página: carta u oficio</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_documento</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_documento_proceso1</td>
    <td>proceso_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>hsm_configuracion_id</td>
    <td>hsm_configuracion_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Documento que se muestra al usuario</td>
  </tr>
</table>


# etapa 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>etapa</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tarea_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea a la cual pertenece la etapa</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>usuario_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Usuario que realiza la etapa</td>
  </tr>
  <tr>
    <td></td>
    <td>pendiente</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Indica si la etapa esta pendiente</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>etapa_ancestro_split_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_at</td>
    <td></td>
    <td>Date</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Indica la fecha de vencimiento de la etapa</td>
  </tr>
  <tr>
    <td></td>
    <td>created_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Indica la fecha de creación de la etapa</td>
  </tr>
  <tr>
    <td></td>
    <td>updated_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Indica la fecha de la última modificación realizada a la etapa</td>
  </tr>
  <tr>
    <td></td>
    <td>ended_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Indica la fecha en que se finalizó la etapa</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tramite_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del trámite al cual pertenece la etapa</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_etapa</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_etapa_tarea1</td>
    <td>tarea_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_etapa_usuario1</td>
    <td>usuario_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_etapa_tramite1</td>
    <td>tramite_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>etapa_ancestro_split_id</td>
    <td>etapa_ancestro_split_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene las etapas de un trámite</td>
  </tr>
</table>


# evento 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>evento</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>regla</td>
    <td></td>
    <td>Varchar(512)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Condición que debe ocurrir para que se ejecute el evento</td>
  </tr>
  <tr>
    <td></td>
    <td>instante</td>
    <td></td>
    <td>Enum(antes', 'despues')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Indica cuando se realiza la acción: 'antes' o 'despues' de hacer la tarea</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tarea_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea a la que pertenece el evento</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>accion_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la acción que se ejecutará en el evento</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>paso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del paso en que ejecutará el evento</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>evento_externo_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del evento externo, si es que existiera</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_evento</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_evento_tarea1</td>
    <td>tarea_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_evento_accion1</td>
    <td>accion_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>paso_id</td>
    <td>paso_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fke_evento_externo_foreign_key</td>
    <td>evento_externo_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Configuración de algun servicio que se desea ejecutar</td>
  </tr>
</table>


# evento_externo 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>evento_externo</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>latin1</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del evento</td>
  </tr>
  <tr>
    <td></td>
    <td>metodo</td>
    <td></td>
    <td>Enum(GET', 'POST', 'PUT')</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Método del servicio al que debe consultar</td>
  </tr>
  <tr>
    <td></td>
    <td>url</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>URI del servicio a la que debe consultar</td>
  </tr>
  <tr>
    <td></td>
    <td>mensaje</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Mensaje que enviará al servicio</td>
  </tr>
  <tr>
    <td></td>
    <td>regla</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Regla de negocio que debe ser verdad para que se pueda ejecutar el servicio</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tarea_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea que utiliza el servicio</td>
  </tr>
  <tr>
    <td></td>
    <td>opciones</td>
    <td></td>
    <td>Text</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Propiedades que se enviarán al servicio</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_evento_externo</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>eetarea_foreign_key</td>
    <td>tarea_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Configuración de algun servicio externo que se desea ejecutar</td>
  </tr>
</table>


# feriado 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>feriado</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>fecha</td>
    <td></td>
    <td>Date</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Fecha del dia que es feriado</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_feriado</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fecha_UNIQUE</td>
    <td>fecha</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Indica los dias que son feriados</td>
  </tr>
</table>


# file 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>file</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>filename</td>
    <td></td>
    <td>Varchar(255)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del archivo</td>
  </tr>
  <tr>
    <td></td>
    <td>tipo</td>
    <td></td>
    <td>Enum(dato', 'documento')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Tipo de archivo: 'dato' o 'documento'</td>
  </tr>
  <tr>
    <td></td>
    <td>llave</td>
    <td></td>
    <td>Varchar(12)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Clave para ver el documento</td>
  </tr>
  <tr>
    <td></td>
    <td>llave_copia</td>
    <td></td>
    <td>Varchar(40)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Clave para obtener la copia del documento</td>
  </tr>
  <tr>
    <td></td>
    <td>llave_firma</td>
    <td></td>
    <td>Varchar(12)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Clave para poder firmar con token el documento</td>
  </tr>
  <tr>
    <td></td>
    <td>validez</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Indica los dias de validez que tiene el archivo</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tramite_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del trámite al cual pertenece el archivo</td>
  </tr>
  <tr>
    <td></td>
    <td>created_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Fecha de creación del archivo</td>
  </tr>
  <tr>
    <td></td>
    <td>updated_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Fecha de la última actualización del archivo</td>
  </tr>
  <tr>
    <td></td>
    <td>validez_habiles</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Indica si los dias de validez del archivo incluye solo a dias habiles o no</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_file</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>filename_tipo</td>
    <td>filename, tipo</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_file_tramite1</td>
    <td>tramite_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Almacena los datos de todos los archivos que se suben a la cuenta</td>
  </tr>
</table>


# formulario 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>formulario</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del fomulario</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>proceso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso al cual pertenece</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_formulario</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_formulario_proceso1</td>
    <td>proceso_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Formulario web que se muestra al usuario para que ingrese datos</td>
  </tr>
</table>


# grupo_usuarios 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>grupo_usuarios</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del grupo</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del grupo</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_grupo_usuarios</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>grupo_usuarios_UNIQUE</td>
    <td>cuenta_id, nombre</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_grupo_usuarios_cuenta1</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene a los grupos de usuarios</td>
  </tr>
</table>


# grupo_usuarios_has_usuario 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>grupo_usuarios_has_usuario</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PFK</td>
    <td>grupo_usuarios_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del grupo de usuarios</td>
  </tr>
  <tr>
    <td>PFK</td>
    <td>usuario_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del usuario</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_grupo_usuarios_has_usuario</td>
    <td>grupo_usuarios_id, usuario_id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_grupo_usuarios_has_usuario_usuario1</td>
    <td>usuario_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_grupo_usuarios_has_usuario_grupo_usuarios1</td>
    <td>grupo_usuarios_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene a los usuarios que pertenecen a un grupo de usuario</td>
  </tr>
</table>


# hsm_configuracion 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>hsm_configuracion</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del la firma eletrónica avanzada HSM</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta a la que pertenece la configuración de firma electrónica avanzada</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_hsm_configuracion</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>nombre_UNIQUE</td>
    <td>nombre</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_hsm_configuracion_cuenta1</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene las Firmas Electronicas Avanzadas de un documento</td>
  </tr>
</table>


# migration_version 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>migration_version</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td></td>
    <td>version</td>
    <td></td>
    <td>Int(11)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Etapa ancestro que provocó la separación del flujo. (Sirve para calcular cuando se puede hacer la union del flujo)</td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene las versiones de los fuentes de SIMPLE</td>
  </tr>
</table>


# paso 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>paso</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>orden</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Orden en que se ejecutará el paso</td>
  </tr>
  <tr>
    <td></td>
    <td>modo</td>
    <td></td>
    <td>Enum(edicion', 'visualizacion')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Como se accederá al formulario: 'edicion' o 'visualizacion'</td>
  </tr>
  <tr>
    <td></td>
    <td>regla</td>
    <td></td>
    <td>Varchar(512)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>La condicion que se debe cumplir para que se ejecute el paso</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>formulario_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de formulario que se utilizará</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>tarea_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea a la que pertence el paso</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_paso</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_paso_formulario1</td>
    <td>formulario_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_paso_tarea1</td>
    <td>tarea_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene los pasos de una etapa</td>
  </tr>
</table>


# proceso 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>proceso</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del proceso</td>
  </tr>
  <tr>
    <td></td>
    <td>width</td>
    <td></td>
    <td>Varchar(8)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'100%'</td>
    <td>Ancho del diagrama de proceso</td>
  </tr>
  <tr>
    <td></td>
    <td>height</td>
    <td></td>
    <td>Varchar(8)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'800px'</td>
    <td>Alto del diagrama de proceso</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta a la que pertenece el proceso</td>
  </tr>
  <tr>
    <td></td>
    <td>proc_cont</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contador de trámites inicados por proceso</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_proceso</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_proceso_cuenta1</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Configuración de un proceso (backend) que tiene una cuenta</td>
  </tr>
</table>


# reporte 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>reporte</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del reporte</td>
  </tr>
  <tr>
    <td></td>
    <td>campos</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Campos del reporte almacenados en formato JSON</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>proceso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso al que pertenece el reporte</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_reporte</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_reporte_proceso1</td>
    <td>proceso_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Información para la gestión de cada sitio</td>
  </tr>
</table>


# tarea 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>tarea</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>identificador</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificacion de la tarea en la hoja de trabajo</td>
  </tr>
  <tr>
    <td></td>
    <td>inicial</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si es una tarea inicial o no</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de la tarea</td>
  </tr>
  <tr>
    <td></td>
    <td>posx</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Posición con respecto al eje X en la hoja de trabajo de la tarea</td>
  </tr>
  <tr>
    <td></td>
    <td>posy</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Posición con respecto al eje Y en la hoja de trabajo de la tarea</td>
  </tr>
  <tr>
    <td></td>
    <td>asignacion</td>
    <td></td>
    <td>Enum(ciclica', 'manual', 'autoservicio', 'usuario')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'ciclica'</td>
    <td>Modo de asignación: 'ciclica','manual','autoservicio','usuario'</td>
  </tr>
  <tr>
    <td></td>
    <td>asignacion_usuario</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>ID de usuario al que se le va a asignar en caso que modo de asignacion sea 'usuario'</td>
  </tr>
  <tr>
    <td></td>
    <td>asignacion_notificar</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si se le debe notificar via email al usuario que se le asigna esta tarea</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>proceso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso al que pertenece la tarea</td>
  </tr>
  <tr>
    <td></td>
    <td>almacenar_usuario</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Se almacena el usuario o no</td>
  </tr>
  <tr>
    <td></td>
    <td>almacenar_usuario_variable</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Nombre de la variable con que se debe almacenar</td>
  </tr>
  <tr>
    <td></td>
    <td>acceso_modo</td>
    <td></td>
    <td>Enum(grupos_usuarios', 'publico', 'registrados', 'claveunica')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'grupos_usuarios'</td>
    <td>Quienes pueden acceder: grupos_usuarios, publico o registrados</td>
  </tr>
  <tr>
    <td></td>
    <td>activacion</td>
    <td></td>
    <td>Enum(si', 'no', 'entre_fechas')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'si'</td>
    <td>Inidica cuando está activa la tarea: 'si','no','entre_fechas'</td>
  </tr>
  <tr>
    <td></td>
    <td>activacion_inicio</td>
    <td></td>
    <td>Date</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Si es que la activacion es entre_fechas, esta seria la fecha de inicio</td>
  </tr>
  <tr>
    <td></td>
    <td>activacion_fin</td>
    <td></td>
    <td>Date</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Si es que la activacion es entre_fechas, esta seria la fecha de fin</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si tiene vencimiento o no</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_valor</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'5'</td>
    <td>Entero que indica el valor del vencimiento</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_unidad</td>
    <td></td>
    <td>Enum(D','W','M','Y')</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Texto que indica la unidad del vencimiento. Ej: days, weeks, months, etc.</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_habiles</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Si solo se deben considera dias habiles para el vencimiento</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_notificar</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si se debe notificar en caso de que se acerque la fecha de vencimiento</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_notificar_email</td>
    <td></td>
    <td>Varchar(255)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Indica desde cuantos dias de anticipacion se debe notificar la fecha de vencimiento</td>
  </tr>
  <tr>
    <td></td>
    <td>vencimiento_notificar_dias</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'1'</td>
    <td>Cual es el email donde se debe notificar</td>
  </tr>
  <tr>
    <td></td>
    <td>grupos_usuarios</td>
    <td></td>
    <td>Text</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>En caso que el modo de acceso sea grupos_usuarios, aqui se listan separados por coma los grupos.</td>
  </tr>
  <tr>
    <td></td>
    <td>paso_confirmacion</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'1'</td>
    <td>Boolean que indica si se debe incorporar una última pantalla de confirmación antes de avanzar la tarea</td>
  </tr>
  <tr>
    <td></td>
    <td>previsualizacion</td>
    <td></td>
    <td>Text</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Texto de previsualizacion de la tarea al aparecer en las bandejas de entrada</td>
  </tr>
  <tr>
    <td></td>
    <td>externa</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si la tarea es externa para que pueda ejecutar servicios</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_tarea</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>identificador_proceso</td>
    <td>identificador, proceso_id</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_tarea_proceso1</td>
    <td>proceso_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Tareas que tiene un proceso</td>
  </tr>
</table>


# tarea_has_grupo_usuarios 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>tarea_has_grupo_usuarios</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PFK</td>
    <td>tarea_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la tarea que se asocia al grupo de usuarios</td>
  </tr>
  <tr>
    <td>PFK</td>
    <td>grupo_usuarios_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del grupo de usuarios</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_tarea_has_grupo_usuarios</td>
    <td>tarea_id, grupo_usuarios_id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_tarea_has_grupo_usuarios_grupo_usuarios1</td>
    <td>grupo_usuarios_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_tarea_has_grupo_usuarios_tarea1</td>
    <td>tarea_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Une una tarea a un grupo de usuarios</td>
  </tr>
</table>


# tramite 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>tramite</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>proceso_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador del proceso al que pertenece el trámite</td>
  </tr>
  <tr>
    <td></td>
    <td>pendiente</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Indica si el trámite ya se realizó o no</td>
  </tr>
  <tr>
    <td></td>
    <td>created_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Fecha de Inicio del Trámite</td>
  </tr>
  <tr>
    <td></td>
    <td>updated_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Fecha de Modificación del Trámite</td>
  </tr>
  <tr>
    <td></td>
    <td>ended_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Fecha de Finalización del Trámite</td>
  </tr>
  <tr>
    <td></td>
    <td>tramite_proc_cont</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Dias vencidos de etapas actuales del Trámite</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_tramite</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_tramite_proceso1</td>
    <td>proceso_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Datos que relleno un usuario de un proceso</td>
  </tr>
</table>


# usuario 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>usuario</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>usuario</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>username</td>
  </tr>
  <tr>
    <td></td>
    <td>password</td>
    <td></td>
    <td>Varchar(256)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Contraseña del usuario (encriptada)</td>
  </tr>
  <tr>
    <td></td>
    <td>rut</td>
    <td></td>
    <td>Varchar(16)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>RUN de la persona</td>
  </tr>
  <tr>
    <td></td>
    <td>nombres</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Nombres</td>
  </tr>
  <tr>
    <td></td>
    <td>apellido_paterno</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Apellido paterno</td>
  </tr>
  <tr>
    <td></td>
    <td>apellido_materno</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Apellido materno</td>
  </tr>
  <tr>
    <td></td>
    <td>email</td>
    <td></td>
    <td>Varchar(255)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Correo electrónico del usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>registrado</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'1'</td>
    <td>Indica si el usuario está  registrado completamente</td>
  </tr>
  <tr>
    <td></td>
    <td>vacaciones</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si el usuario está  disponible o no</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta a la que pertenece el usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>salt</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contiene 32 caracteres alfanuméricos generados aleatoriamente, para agregar mayor complejidad a la contraseña</td>
  </tr>
  <tr>
    <td></td>
    <td>open_id</td>
    <td></td>
    <td>Tinyint(1)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td>'0'</td>
    <td>Indica si la creacion del usuario se realizó a traves de ClaveUnica</td>
  </tr>
  <tr>
    <td></td>
    <td>reset_token</td>
    <td></td>
    <td>Varchar(40)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Token que se envia al usuario cuando quiere reestablecer su contraseña, contiene 16 caracteres alfanuméricos aleatorios</td>
  </tr>
  <tr>
    <td></td>
    <td>created_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>fecha de creacion</td>
  </tr>
  <tr>
    <td></td>
    <td>updated_at</td>
    <td></td>
    <td>Datetime</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>fecha de ultima modificacion</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_usuario</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>usuario_UNIQUE</td>
    <td>usuario, open_id</td>
    <td>YES</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>fk_usuario_cuenta1</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>email_idx</td>
    <td>email, open_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>rut_idx</td>
    <td>rut</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene los usuarios que tienen acceso al modulo FrontEnd</td>
  </tr>
</table>


# usuario_backend 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>usuario_backend</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>email</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Correo electrónico del usuario, utilizado como usuario de autenticación</td>
  </tr>
  <tr>
    <td></td>
    <td>password</td>
    <td></td>
    <td>Varchar(255)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contraseña del usuario (encriptada)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>apellidos</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Apellidos del usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>rol</td>
    <td></td>
    <td>Varchar(150)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Almacena los roles (nombre) separados por coma (,)</td>
  </tr>
  <tr>
    <td></td>
    <td>salt</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contiene 32 caracteres alfanuméricos generados aleatoriamente, que se agregan a la contraseña para agregar mayor complejidad a esta</td>
  </tr>
  <tr>
    <td></td>
    <td>reset_token</td>
    <td></td>
    <td>Varchar(40)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Token que se envia al usuario cuando quiere reestablecer su contraseña, contiene 16 caracteres alfanuméricos aleatorios</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta a la que pertenece el usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>procesos</td>
    <td></td>
    <td>Varchar(150)</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td>NULL</td>
    <td>Almacena los procesos (id) separados por coma (,) sobre lo</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_usuario_backend</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_usuario_backend_cuenta1</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene los usuarios que tienen acceso al modulo BackEnd</td>
  </tr>
</table>


# usuario_manager 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>usuario_manager</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla</td>
  </tr>
  <tr>
    <td></td>
    <td>usuario</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de usuario de autenticación</td>
  </tr>
  <tr>
    <td></td>
    <td>password</td>
    <td></td>
    <td>Varchar(255)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contraseña del usuario (encriptada)</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre de usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>apellidos</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Apellidos del usuario</td>
  </tr>
  <tr>
    <td></td>
    <td>salt</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Contiene 32 caracteres alfanuméricos generados aleatoriamente, para agregar mayor complejidad a la contraseña</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_usuario_manager</td>
    <td>id</td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene los usuarios que tienen acceso al modulo Manager</td>
  </tr>
</table>


# widget 

### Información General

<table>
  <tr>
    <td>Caption</td>
    <td>widget</td>
  </tr>
</table>
<br>

### Propiedades de la Entidad

<table>
  <tr>
    <td>Table Type</td>
    <td>InnoDB</td>
  </tr>
  <tr>
    <td>Character Set</td>
    <td>utf8</td>
  </tr>
  <tr>
    <td>Row Format</td>
    <td>Default</td>
  </tr>
</table>
<br>

### Atributos

<table>
  <tr>
    <td>Key</td>
    <td>Attribute Name</td>
    <td>Domain</td>
    <td>Data Type</td>
    <td>Not Null</td>
    <td>Unique</td>
    <td>Check</td>
    <td>Default</td>
    <td>Comments</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>PK de la tabla (correlativo)</td>
  </tr>
  <tr>
    <td></td>
    <td>tipo</td>
    <td></td>
    <td>Varchar(32)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Tipo de widget</td>
  </tr>
  <tr>
    <td></td>
    <td>nombre</td>
    <td></td>
    <td>Varchar(128)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Nombre del widget</td>
  </tr>
  <tr>
    <td></td>
    <td>posicion</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Posición en que se mostrará el widget</td>
  </tr>
  <tr>
    <td></td>
    <td>config</td>
    <td></td>
    <td>Text</td>
    <td>NO</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Datos de configuración del widget</td>
  </tr>
  <tr>
    <td>FK</td>
    <td>cuenta_id</td>
    <td></td>
    <td>Int(10)</td>
    <td>YES</td>
    <td>NO</td>
    <td>NO</td>
    <td></td>
    <td>Identificador de la cuenta a la que pertenece</td>
  </tr>
</table>
<br>

### Llaves

<table>
  <tr>
    <td>Key Type</td>
    <td>Constraint Name</td>
    <td>Atributos</td>
  </tr>
  <tr>
    <td>PK</td>
    <td>PK_widget</td>
    <td>id</td>
  </tr>
</table>
<br>

### Indices

<table>
  <tr>
    <td>Index Name</td>
    <td>Atributos</td>
    <td>Unique</td>
    <td>Descending</td>
    <td>Clustered</td>
  </tr>
  <tr>
    <td>fk_widget_cuenta1</td>
    <td>cuenta_id</td>
    <td>NO</td>
    <td colspan="2"></td>
  </tr>
</table>
<br>

### Comentarios

<table>
  <tr>
    <td>Contiene la configuración de ciertos artefactos que muestran informacion de una cuenta</td>
  </tr>
</table>


