<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">accion</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de la acción</td>

</tr>

<tr>

<td class="tabdata">tipo</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Tipo de acción: "enviar_correo", "webservice" o "variable"</td>

</tr>

<tr>

<td class="tabdata">extra</td>

<td class="tabdata">Text</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Guarda los datos ingresados en el formulario, independiente del tipo de acción escogida</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso al cual pertenece la acción</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_accion</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_trigger_proceso1</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Almacena las acciones que puede realizar un Proceso en algun Evento</td>

</tr>

</tbody>

</table>

<div id="Table_{C4740C4E-0802-4AD6-BA80-BD3F7C895191}" class="item"><a name="Table_{C4740C4E-0802-4AD6-BA80-BD3F7C895191}"></a>

<div class="caption1">

acontecimiento

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">acontecimiento</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">latin1</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">estado</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Si esta disponible el acontecimiento</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">evento_externo_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del evento externo</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">etapa_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la etapa a la que corresponde el acontecimiento</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_acontecimiento</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">ac_evento_externo_foreign_key</td>

<td class="tabdata">evento_externo_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">ac_etapa_foreign_key</td>

<td class="tabdata">etapa_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Evento que utiliza un servicio externo</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{FA698716-E4CF-4C24-8416-C366389938F6}" class="item"><a name="Table_{FA698716-E4CF-4C24-8416-C366389938F6}"></a>

<div class="caption1">

auditoria_operaciones

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">auditoria_operaciones</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">latin1</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">fecha</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Fecha y hora exacta en que se realiza la acción</td>

</tr>

<tr>

<td class="tabdata">motivo</td>

<td class="tabdata">Varchar(512)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Motivo de la modificación ingresada por el usuario</td>

</tr>

<tr>

<td class="tabdata">detalles</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Datos cambiados en la acción en formato JSON</td>

</tr>

<tr>

<td class="tabdata">operacion</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Acción realizada</td>

</tr>

<tr>

<td class="tabdata">usuario</td>

<td class="tabdata">Varchar(390)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Datos el usuario que realiza la acción</td>

</tr>

<tr>

<td class="tabdata">proceso</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso en donde se realiza la acción</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta en donde se realiza la acción</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_auditoria_operaciones</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_cuenta</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Almacena las acciones auditadas en el sistema</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{66D08A2A-CBCB-43D7-B4DF-736DA334E8B8}" class="item"><a name="Table_{66D08A2A-CBCB-43D7-B4DF-736DA334E8B8}"></a>

<div class="caption1">

campo

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">campo</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del campo</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del campo</td>

</tr>

<tr>

<td class="tabdata">readonly</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Si es de solo lectura (solo lo tiene los que permiten ingresar datos)</td>

</tr>

<tr>

<td class="tabdata">valor_default</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Valor por defecto que tendrá el campo</td>

</tr>

<tr>

<td class="tabdata">posicion</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Posición con respecto al eje X, no existe posicion en el eje Y (solo un campo por posición)</td>

</tr>

<tr>

<td class="tabdata">tipo</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Tipo de campo</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">formulario_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del formulario al que pertenece el campo</td>

</tr>

<tr>

<td class="tabdata">etiqueta</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Descripción o texto que mostrará el campo</td>

</tr>

<tr>

<td class="tabdata">ayuda</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Texto que entrega mas información con respecto al campo, la información se despliega baja el campo</td>

</tr>

<tr>

<td class="tabdata">validacion</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Reglas de validación del campo en un arreglo</td>

</tr>

<tr>

<td class="tabdata">dependiente_tipo</td>

<td class="tabdata">Enum(string', 'regex')</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'string'</td>

<td class="tabdata">Si el valor del campo se comparara con un valor "string" o una expresión regular "regex"</td>

</tr>

<tr>

<td class="tabdata">dependiente_campo</td>

<td class="tabdata">Varchar(64)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Si depende del valor de otro campo</td>

</tr>

<tr>

<td class="tabdata">dependiente_valor</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Valor que debe tener el campo dependiente</td>

</tr>

<tr>

<td class="tabdata">datos</td>

<td class="tabdata">Text</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Guarda los datos ingresados en el campo</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">documento_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de un documento previamente diseñado en el proceso, el cual será descargado al hacer clic sobre el campo (solo lo utiliza el campo de tipo "Documento")</td>

</tr>

<tr>

<td class="tabdata">extra</td>

<td class="tabdata">Text</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Guarda información adicional que se requiera guardar del campo</td>

</tr>

<tr>

<td class="tabdata">dependiente_relacion</td>

<td class="tabdata">Enum(==','!=')</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'=='</td>

<td class="tabdata">Operador que comparará la dependencia, puede ser "=" o "!="</td>

</tr>

<tr>

<td class="tabdata">agenda_campo</td>

<td class="tabdata">Bigint(20)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Identificador de la agenda</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_campo</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_campo_formulario1</td>

<td class="tabdata">formulario_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_campo_documento1</td>

<td class="tabdata">documento_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene la informacíon de un campo de un formulario o documento</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{27CF8D51-E111-4D7D-ABD2-2B44926E2485}" class="item"><a name="Table_{27CF8D51-E111-4D7D-ABD2-2B44926E2485}"></a>

<div class="caption1">

conexion

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">conexion</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tarea_id_origen</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea origen</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tarea_id_destino</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea destino</td>

</tr>

<tr>

<td class="tabdata">tipo</td>

<td class="tabdata">Enum(secuencial', 'evaluacion', 'paralelo', 'paralelo_evaluacion', 'union')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Tipo de conexión: 'secuencial', 'evaluacion', 'paralelo', 'paralelo_evaluacion' y 'union'</td>

</tr>

<tr>

<td class="tabdata">regla</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Regla que se debe cumplir para que llegue a la tarea destino</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_conexion</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">tarea_origen_destino</td>

<td class="tabdata">tarea_id_origen, tarea_id_destino</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_ruta_tarea</td>

<td class="tabdata">tarea_id_origen</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_ruta_tarea1</td>

<td class="tabdata">tarea_id_destino</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Une a dos tareas</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{12E9904B-35CF-4BA0-B16A-5DB66E2B8329}" class="item"><a name="Table_{12E9904B-35CF-4BA0-B16A-5DB66E2B8329}"></a>

<div class="caption1">

config

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">config</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">latin1</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">idpar</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador que indica el tipo de configuración</td>

</tr>

<tr>

<td class="tabdata">endpoint</td>

<td class="tabdata">Varchar(50)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Texto que indica el tipo de configuración</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(50)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del parámetro</td>

</tr>

<tr>

<td class="tabdata">nombre_visible</td>

<td class="tabdata">Varchar(50)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Nombre de la configuración que se muestra al usuario</td>

</tr>

<tr>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece la configuración</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_config</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Configuración de temas generales de la cuenta</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{B754445E-A9DE-40B0-8BA1-FFF493858F37}" class="item"><a name="Table_{B754445E-A9DE-40B0-8BA1-FFF493858F37}"></a>

<div class="caption1">

config_general

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">config_general</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">latin1</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">componente</td>

<td class="tabdata">Varchar(45)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Componente que usará con configuración</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">cuenta</td>

<td class="tabdata">Int(2)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contador de la configuración</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">llave</td>

<td class="tabdata">Varchar(80)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Clave del datos de configuración</td>

</tr>

<tr>

<td class="tabdata">valor</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Datos de configuración de la llave</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_config_general</td>

<td class="tabdata" width="60%">componente, cuenta, llave</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Configuración de temas generales de SIMPLE</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{418D3153-CC70-41CC-9ACD-4BBA063A95E4}" class="item"><a name="Table_{418D3153-CC70-41CC-9ACD-4BBA063A95E4}"></a>

<div class="caption1">

cuenta

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">cuenta</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de la cuenta, será subdominio de simple</td>

</tr>

<tr>

<td class="tabdata">nombre_largo</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Título que se mostrará en el sitio que se mostrará al usuario frontend</td>

</tr>

<tr>

<td class="tabdata">mensaje</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Mensaje de bienvenida del sitio que se mostrará al usuario frontend</td>

</tr>

<tr>

<td class="tabdata">logo</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Logo de la cuenta</td>

</tr>

<tr>

<td class="tabdata">api_token</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Token de comunicación con ClaveUnica</td>

</tr>

<tr>

<td class="tabdata">descarga_masiva</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'1'</td>

<td class="tabdata">Indica si se puede descargar la cuenta o partes de ella</td>

</tr>

<tr>

<td class="tabdata">client_id</td>

<td class="tabdata">Varchar(64)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Identificador de la cuenta en ClaveUnica</td>

</tr>

<tr>

<td class="tabdata">client_secret</td>

<td class="tabdata">Varchar(64)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Identificador secreto de la cuenta en ClaveUnica</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_cuenta</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">nombre</td>

<td class="tabdata">YES</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Configuración de una cuenta (manager)</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{DFC884AC-49C2-4C26-9134-42ADC819C6F9}" class="item"><a name="Table_{DFC884AC-49C2-4C26-9134-42ADC819C6F9}"></a>

<div class="caption1">

cuenta_has_config

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">cuenta_has_config</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">latin1</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">idpar</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador que indica el tipo de configuración | 1=plantillas, 2=modelador</td>

</tr>

<tr>

<td class="tabdata">config_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del dato configurado</td>

</tr>

<tr>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece la configuración</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene configuraciones genericas de una cuenta, como, la plantilla o el modelador que usa</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{147E1762-4CFF-4739-8BE4-71226C70363D}" class="item"><a name="Table_{147E1762-4CFF-4739-8BE4-71226C70363D}"></a>

<div class="caption1">

dato_seguimiento

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">dato_seguimiento</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del seguimiento</td>

</tr>

<tr>

<td class="tabdata">valor</td>

<td class="tabdata">Mediumtext</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Datos a los que se le realiza seguimiento</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">etapa_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la etapa a la que corresponde el seguimiento</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_dato_seguimiento</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">nombre_etapa</td>

<td class="tabdata">nombre, etapa_id</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_dato_seguimiento_etapa1</td>

<td class="tabdata">etapa_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Datos de auditoria que contiene los cambios realizados a una Etapa</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{7E9AA4DF-332A-4D47-8410-3B351BCFBBE5}" class="item"><a name="Table_{7E9AA4DF-332A-4D47-8410-3B351BCFBBE5}"></a>

<div class="caption1">

documento

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">documento</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">tipo</td>

<td class="tabdata">Enum(blanco', 'certificado')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'blanco'</td>

<td class="tabdata">Tipo de documento: blanco o certificado</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del documento</td>

</tr>

<tr>

<td class="tabdata">contenido</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contenido del documento en formato HTML junto con expresiones SIMPLE</td>

</tr>

<tr>

<td class="tabdata">servicio</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Servicio que emite el documento</td>

</tr>

<tr>

<td class="tabdata">servicio_url</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">URI de la pagina web del servicio</td>

</tr>

<tr>

<td class="tabdata">logo</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Logo del servicio (ubicación del archivo subido)</td>

</tr>

<tr>

<td class="tabdata">timbre</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Timbre del servicio (ubicación del archivo subido)</td>

</tr>

<tr>

<td class="tabdata">firmador_nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de la persona que firma el documento</td>

</tr>

<tr>

<td class="tabdata">firmador_cargo</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Cargo de la persona que firma el documento</td>

</tr>

<tr>

<td class="tabdata">firmador_servicio</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Servicio al que pertenece la persona que firma</td>

</tr>

<tr>

<td class="tabdata">firmador_imagen</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Imagen con al firma de la persona (ubicación del archivo subido)</td>

</tr>

<tr>

<td class="tabdata">validez</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Cantidad de días de validez (Dejar en blanco para periodo ilimitado, 0 para no mostrar validez)</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">hsm_configuracion_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la firma eletronica avanzada que se utilizará</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso al que pertenece el documento</td>

</tr>

<tr>

<td class="tabdata">subtitulo</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Subtítulo del certificado</td>

</tr>

<tr>

<td class="tabdata">titulo</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Título del certificado</td>

</tr>

<tr>

<td class="tabdata">validez_habiles</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Indicar si los días de validez incluyen solo días hábiles</td>

</tr>

<tr>

<td class="tabdata">tamano</td>

<td class="tabdata">Enum(letter', 'legal')</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'letter'</td>

<td class="tabdata">Tamaño de la página: carta u oficio</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_documento</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_documento_proceso1</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">hsm_configuracion_id</td>

<td class="tabdata">hsm_configuracion_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Documento que se muestra al usuario</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{810FA583-F189-4604-8B1A-ED9EEC2D6736}" class="item"><a name="Table_{810FA583-F189-4604-8B1A-ED9EEC2D6736}"></a>

<div class="caption1">

etapa

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">etapa</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea a la cual pertenece la etapa</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">usuario_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Usuario que realiza la etapa</td>

</tr>

<tr>

<td class="tabdata">pendiente</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Indica si la etapa esta pendiente</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">etapa_ancestro_split_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">vencimiento_at</td>

<td class="tabdata">Date</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Indica la fecha de vencimiento de la etapa</td>

</tr>

<tr>

<td class="tabdata">created_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Indica la fecha de creación de la etapa</td>

</tr>

<tr>

<td class="tabdata">updated_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Indica la fecha de la última modificación realizada a la etapa</td>

</tr>

<tr>

<td class="tabdata">ended_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Indica la fecha en que se finalizó la etapa</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tramite_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del trámite al cual pertenece la etapa</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_etapa</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_etapa_tarea1</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_etapa_usuario1</td>

<td class="tabdata">usuario_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_etapa_tramite1</td>

<td class="tabdata">tramite_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">etapa_ancestro_split_id</td>

<td class="tabdata">etapa_ancestro_split_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene las etapas de un trámite</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{E9749ADF-FD98-4B22-8A7A-53D39A806B46}" class="item"><a name="Table_{E9749ADF-FD98-4B22-8A7A-53D39A806B46}"></a>

<div class="caption1">

evento

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">evento</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">regla</td>

<td class="tabdata">Varchar(512)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Condición que debe ocurrir para que se ejecute el evento</td>

</tr>

<tr>

<td class="tabdata">instante</td>

<td class="tabdata">Enum(antes', 'despues')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Indica cuando se realiza la acción: 'antes' o 'despues' de hacer la tarea</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea a la que pertenece el evento</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">accion_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la acción que se ejecutará en el evento</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">paso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del paso en que ejecutará el evento</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">evento_externo_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del evento externo, si es que existiera</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_evento</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_evento_tarea1</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_evento_accion1</td>

<td class="tabdata">accion_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">paso_id</td>

<td class="tabdata">paso_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fke_evento_externo_foreign_key</td>

<td class="tabdata">evento_externo_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Configuración de algun servicio que se desea ejecutar</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{EE04E8E3-1A9C-4660-911C-BBD27CB1C4C8}" class="item"><a name="Table_{EE04E8E3-1A9C-4660-911C-BBD27CB1C4C8}"></a>

<div class="caption1">

evento_externo

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">evento_externo</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">latin1</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del evento</td>

</tr>

<tr>

<td class="tabdata">metodo</td>

<td class="tabdata">Enum(GET', 'POST', 'PUT')</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Método del servicio al que debe consultar</td>

</tr>

<tr>

<td class="tabdata">url</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">URI del servicio a la que debe consultar</td>

</tr>

<tr>

<td class="tabdata">mensaje</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Mensaje que enviará al servicio</td>

</tr>

<tr>

<td class="tabdata">regla</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Regla de negocio que debe ser verdad para que se pueda ejecutar el servicio</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea que utiliza el servicio</td>

</tr>

<tr>

<td class="tabdata">opciones</td>

<td class="tabdata">Text</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Propiedades que se enviarán al servicio</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_evento_externo</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">eetarea_foreign_key</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Configuración de algun servicio externo que se desea ejecutar</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{87B96476-8C37-479E-A3CD-91529116E635}" class="item"><a name="Table_{87B96476-8C37-479E-A3CD-91529116E635}"></a>

<div class="caption1">

feriado

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">feriado</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">fecha</td>

<td class="tabdata">Date</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Fecha del dia que es feriado</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_feriado</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fecha_UNIQUE</td>

<td class="tabdata">fecha</td>

<td class="tabdata">YES</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Indica los dias que son feriados</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{135D68C3-54E5-4AA4-A997-4869B56E12F3}" class="item"><a name="Table_{135D68C3-54E5-4AA4-A997-4869B56E12F3}"></a>

<div class="caption1">

file

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">file</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">filename</td>

<td class="tabdata">Varchar(255)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del archivo</td>

</tr>

<tr>

<td class="tabdata">tipo</td>

<td class="tabdata">Enum(dato', 'documento')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Tipo de archivo: 'dato' o 'documento'</td>

</tr>

<tr>

<td class="tabdata">llave</td>

<td class="tabdata">Varchar(12)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Clave para ver el documento</td>

</tr>

<tr>

<td class="tabdata">llave_copia</td>

<td class="tabdata">Varchar(40)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Clave para obtener la copia del documento</td>

</tr>

<tr>

<td class="tabdata">llave_firma</td>

<td class="tabdata">Varchar(12)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Clave para poder firmar con token el documento</td>

</tr>

<tr>

<td class="tabdata">validez</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Indica los dias de validez que tiene el archivo</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tramite_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del trámite al cual pertenece el archivo</td>

</tr>

<tr>

<td class="tabdata">created_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Fecha de creación del archivo</td>

</tr>

<tr>

<td class="tabdata">updated_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Fecha de la última actualización del archivo</td>

</tr>

<tr>

<td class="tabdata">validez_habiles</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Indica si los dias de validez del archivo incluye solo a dias habiles o no</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_file</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">filename_tipo</td>

<td class="tabdata">filename, tipo</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_file_tramite1</td>

<td class="tabdata">tramite_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Almacena los datos de todos los archivos que se suben a la cuenta</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{30BDD2D6-D60F-47D9-8C46-F97DEA020060}" class="item"><a name="Table_{30BDD2D6-D60F-47D9-8C46-F97DEA020060}"></a>

<div class="caption1">

formulario

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">formulario</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del fomulario</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso al cual pertenece</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_formulario</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_formulario_proceso1</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Formulario web que se muestra al usuario para que ingrese datos</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{6162A783-00F3-4ED6-8203-E075A907ABEC}" class="item"><a name="Table_{6162A783-00F3-4ED6-8203-E075A907ABEC}"></a>

<div class="caption1">

grupo_usuarios

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">grupo_usuarios</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del grupo</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del grupo</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_grupo_usuarios</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">grupo_usuarios_UNIQUE</td>

<td class="tabdata">cuenta_id, nombre</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_grupo_usuarios_cuenta1</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene a los grupos de usuarios</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{5CA85179-E60B-494F-9009-00125E9C13F6}" class="item"><a name="Table_{5CA85179-E60B-494F-9009-00125E9C13F6}"></a>

<div class="caption1">

grupo_usuarios_has_usuario

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">grupo_usuarios_has_usuario</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PFK</td>

<td class="tabdata">grupo_usuarios_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del grupo de usuarios</td>

</tr>

<tr>

<td class="tabdata">PFK</td>

<td class="tabdata">usuario_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del usuario</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_grupo_usuarios_has_usuario</td>

<td class="tabdata" width="60%">grupo_usuarios_id, usuario_id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_grupo_usuarios_has_usuario_usuario1</td>

<td class="tabdata">usuario_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_grupo_usuarios_has_usuario_grupo_usuarios1</td>

<td class="tabdata">grupo_usuarios_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene a los usuarios que pertenecen a un grupo de usuario</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{467C84C3-B03D-4CFA-A44E-C1B686227753}" class="item"><a name="Table_{467C84C3-B03D-4CFA-A44E-C1B686227753}"></a>

<div class="caption1">

hsm_configuracion

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">hsm_configuracion</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del la firma eletrónica avanzada HSM</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece la configuración de firma electrónica avanzada</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_hsm_configuracion</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">nombre_UNIQUE</td>

<td class="tabdata">nombre</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_hsm_configuracion_cuenta1</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene las Firmas Electronicas Avanzadas de un documento</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{7DB68AED-0452-44FE-822A-8833435BD65B}" class="item"><a name="Table_{7DB68AED-0452-44FE-822A-8833435BD65B}"></a>

<div class="caption1">

migration_version

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">migration_version</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">version</td>

<td class="tabdata">Int(11)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Etapa ancestro que provocó la separación del flujo. (Sirve para calcular cuando se puede hacer la union del flujo)</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene las versiones de los fuentes de SIMPLE</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{A868E8BF-4584-4045-BD4E-B070FAB17518}" class="item"><a name="Table_{A868E8BF-4584-4045-BD4E-B070FAB17518}"></a>

<div class="caption1">

paso

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">paso</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">orden</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Orden en que se ejecutará el paso</td>

</tr>

<tr>

<td class="tabdata">modo</td>

<td class="tabdata">Enum(edicion', 'visualizacion')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Como se accederá al formulario: 'edicion' o 'visualizacion'</td>

</tr>

<tr>

<td class="tabdata">regla</td>

<td class="tabdata">Varchar(512)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">La condicion que se debe cumplir para que se ejecute el paso</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">formulario_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de formulario que se utilizará</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea a la que pertence el paso</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_paso</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_paso_formulario1</td>

<td class="tabdata">formulario_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_paso_tarea1</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene los pasos de una etapa</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{905A5134-FA87-4154-B7A7-247CDFD7367F}" class="item"><a name="Table_{905A5134-FA87-4154-B7A7-247CDFD7367F}"></a>

<div class="caption1">

proceso

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">proceso</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del proceso</td>

</tr>

<tr>

<td class="tabdata">width</td>

<td class="tabdata">Varchar(8)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'100%'</td>

<td class="tabdata">Ancho del diagrama de proceso</td>

</tr>

<tr>

<td class="tabdata">height</td>

<td class="tabdata">Varchar(8)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'800px'</td>

<td class="tabdata">Alto del diagrama de proceso</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece el proceso</td>

</tr>

<tr>

<td class="tabdata">proc_cont</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contador de trámites inicados por proceso</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_proceso</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_proceso_cuenta1</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Configuración de un proceso (backend) que tiene una cuenta</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{373B9F7B-9EAC-4797-9B21-68C5B1940342}" class="item"><a name="Table_{373B9F7B-9EAC-4797-9B21-68C5B1940342}"></a>

<div class="caption1">

reporte

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">reporte</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del reporte</td>

</tr>

<tr>

<td class="tabdata">campos</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Campos del reporte almacenados en formato JSON</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso al que pertenece el reporte</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_reporte</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_reporte_proceso1</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Información para la gestión de cada sitio</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{C146F000-99BD-4DEF-9A73-15975D5F7A19}" class="item"><a name="Table_{C146F000-99BD-4DEF-9A73-15975D5F7A19}"></a>

<div class="caption1">

tarea

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">tarea</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">identificador</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificacion de la tarea en la hoja de trabajo</td>

</tr>

<tr>

<td class="tabdata">inicial</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si es una tarea inicial o no</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de la tarea</td>

</tr>

<tr>

<td class="tabdata">posx</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Posición con respecto al eje X en la hoja de trabajo de la tarea</td>

</tr>

<tr>

<td class="tabdata">posy</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Posición con respecto al eje Y en la hoja de trabajo de la tarea</td>

</tr>

<tr>

<td class="tabdata">asignacion</td>

<td class="tabdata">Enum(ciclica', 'manual', 'autoservicio', 'usuario')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'ciclica'</td>

<td class="tabdata">Modo de asignación: 'ciclica','manual','autoservicio','usuario'</td>

</tr>

<tr>

<td class="tabdata">asignacion_usuario</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">ID de usuario al que se le va a asignar en caso que modo de asignacion sea 'usuario'</td>

</tr>

<tr>

<td class="tabdata">asignacion_notificar</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si se le debe notificar via email al usuario que se le asigna esta tarea</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso al que pertenece la tarea</td>

</tr>

<tr>

<td class="tabdata">almacenar_usuario</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Se almacena el usuario o no</td>

</tr>

<tr>

<td class="tabdata">almacenar_usuario_variable</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Nombre de la variable con que se debe almacenar</td>

</tr>

<tr>

<td class="tabdata">acceso_modo</td>

<td class="tabdata">Enum(grupos_usuarios', 'publico', 'registrados', 'claveunica')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'grupos_usuarios'</td>

<td class="tabdata">Quienes pueden acceder: grupos_usuarios, publico o registrados</td>

</tr>

<tr>

<td class="tabdata">activacion</td>

<td class="tabdata">Enum(si', 'no', 'entre_fechas')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'si'</td>

<td class="tabdata">Inidica cuando está activa la tarea: 'si','no','entre_fechas'</td>

</tr>

<tr>

<td class="tabdata">activacion_inicio</td>

<td class="tabdata">Date</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Si es que la activacion es entre_fechas, esta seria la fecha de inicio</td>

</tr>

<tr>

<td class="tabdata">activacion_fin</td>

<td class="tabdata">Date</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Si es que la activacion es entre_fechas, esta seria la fecha de fin</td>

</tr>

<tr>

<td class="tabdata">vencimiento</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si tiene vencimiento o no</td>

</tr>

<tr>

<td class="tabdata">vencimiento_valor</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'5'</td>

<td class="tabdata">Entero que indica el valor del vencimiento</td>

</tr>

<tr>

<td class="tabdata">vencimiento_unidad</td>

<td class="tabdata">Enum(D','W','M','Y')</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Texto que indica la unidad del vencimiento. Ej: days, weeks, months, etc.</td>

</tr>

<tr>

<td class="tabdata">vencimiento_habiles</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Si solo se deben considera dias habiles para el vencimiento</td>

</tr>

<tr>

<td class="tabdata">vencimiento_notificar</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si se debe notificar en caso de que se acerque la fecha de vencimiento</td>

</tr>

<tr>

<td class="tabdata">vencimiento_notificar_email</td>

<td class="tabdata">Varchar(255)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Indica desde cuantos dias de anticipacion se debe notificar la fecha de vencimiento</td>

</tr>

<tr>

<td class="tabdata">vencimiento_notificar_dias</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'1'</td>

<td class="tabdata">Cual es el email donde se debe notificar</td>

</tr>

<tr>

<td class="tabdata">grupos_usuarios</td>

<td class="tabdata">Text</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">En caso que el modo de acceso sea grupos_usuarios, aqui se listan separados por coma los grupos.</td>

</tr>

<tr>

<td class="tabdata">paso_confirmacion</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'1'</td>

<td class="tabdata">Boolean que indica si se debe incorporar una última pantalla de confirmación antes de avanzar la tarea</td>

</tr>

<tr>

<td class="tabdata">previsualizacion</td>

<td class="tabdata">Text</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Texto de previsualizacion de la tarea al aparecer en las bandejas de entrada</td>

</tr>

<tr>

<td class="tabdata">externa</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si la tarea es externa para que pueda ejecutar servicios</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_tarea</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">identificador_proceso</td>

<td class="tabdata">identificador, proceso_id</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_tarea_proceso1</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Tareas que tiene un proceso</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{2FE79DB7-2A95-48FD-A981-09A636A9C9B7}" class="item"><a name="Table_{2FE79DB7-2A95-48FD-A981-09A636A9C9B7}"></a>

<div class="caption1">

tarea_has_grupo_usuarios

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">tarea_has_grupo_usuarios</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PFK</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la tarea que se asocia al grupo de usuarios</td>

</tr>

<tr>

<td class="tabdata">PFK</td>

<td class="tabdata">grupo_usuarios_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del grupo de usuarios</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_tarea_has_grupo_usuarios</td>

<td class="tabdata" width="60%">tarea_id, grupo_usuarios_id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_tarea_has_grupo_usuarios_grupo_usuarios1</td>

<td class="tabdata">grupo_usuarios_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">fk_tarea_has_grupo_usuarios_tarea1</td>

<td class="tabdata">tarea_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Une una tarea a un grupo de usuarios</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{7047C2BE-1284-440F-A609-633BC062B754}" class="item"><a name="Table_{7047C2BE-1284-440F-A609-633BC062B754}"></a>

<div class="caption1">

tramite

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">tramite</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador del proceso al que pertenece el trámite</td>

</tr>

<tr>

<td class="tabdata">pendiente</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Indica si el trámite ya se realizó o no</td>

</tr>

<tr>

<td class="tabdata">created_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Fecha de Inicio del Trámite</td>

</tr>

<tr>

<td class="tabdata">updated_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Fecha de Modificación del Trámite</td>

</tr>

<tr>

<td class="tabdata">ended_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Fecha de Finalización del Trámite</td>

</tr>

<tr>

<td class="tabdata">tramite_proc_cont</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Dias vencidos de etapas actuales del Trámite</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_tramite</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_tramite_proceso1</td>

<td class="tabdata">proceso_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Datos que relleno un usuario de un proceso</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{974131BA-8322-4E09-9E10-875FE84CB673}" class="item"><a name="Table_{974131BA-8322-4E09-9E10-875FE84CB673}"></a>

<div class="caption1">

usuario

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">usuario</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">usuario</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">username</td>

</tr>

<tr>

<td class="tabdata">password</td>

<td class="tabdata">Varchar(256)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Contraseña del usuario (encriptada)</td>

</tr>

<tr>

<td class="tabdata">rut</td>

<td class="tabdata">Varchar(16)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">RUN de la persona</td>

</tr>

<tr>

<td class="tabdata">nombres</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Nombres</td>

</tr>

<tr>

<td class="tabdata">apellido_paterno</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Apellido paterno</td>

</tr>

<tr>

<td class="tabdata">apellido_materno</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Apellido materno</td>

</tr>

<tr>

<td class="tabdata">email</td>

<td class="tabdata">Varchar(255)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Correo electrónico del usuario</td>

</tr>

<tr>

<td class="tabdata">registrado</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'1'</td>

<td class="tabdata">Indica si el usuario está registrado completamente</td>

</tr>

<tr>

<td class="tabdata">vacaciones</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si el usuario está disponible o no</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece el usuario</td>

</tr>

<tr>

<td class="tabdata">salt</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contiene 32 caracteres alfanuméricos generados aleatoriamente, para agregar mayor complejidad a la contraseña</td>

</tr>

<tr>

<td class="tabdata">open_id</td>

<td class="tabdata">Tinyint(1)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">'0'</td>

<td class="tabdata">Indica si la creacion del usuario se realizó a traves de ClaveUnica</td>

</tr>

<tr>

<td class="tabdata">reset_token</td>

<td class="tabdata">Varchar(40)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Token que se envia al usuario cuando quiere reestablecer su contraseña, contiene 16 caracteres alfanuméricos aleatorios</td>

</tr>

<tr>

<td class="tabdata">created_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">fecha de creacion</td>

</tr>

<tr>

<td class="tabdata">updated_at</td>

<td class="tabdata">Datetime</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">fecha de ultima modificacion</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_usuario</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">usuario_UNIQUE</td>

<td class="tabdata">usuario, open_id</td>

<td class="tabdata">YES</td>

</tr>

<tr>

<td class="tabdata">fk_usuario_cuenta1</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">email_idx</td>

<td class="tabdata">email, open_id</td>

<td class="tabdata">NO</td>

</tr>

<tr>

<td class="tabdata">rut_idx</td>

<td class="tabdata">rut</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene los usuarios que tienen acceso al modulo FrontEnd</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{F92D4285-2445-4972-B3C7-C93E36ED8671}" class="item"><a name="Table_{F92D4285-2445-4972-B3C7-C93E36ED8671}"></a>

<div class="caption1">

usuario_backend

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">usuario_backend</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">email</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Correo electrónico del usuario, utilizado como usuario de autenticación</td>

</tr>

<tr>

<td class="tabdata">password</td>

<td class="tabdata">Varchar(255)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contraseña del usuario (encriptada)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de usuario</td>

</tr>

<tr>

<td class="tabdata">apellidos</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Apellidos del usuario</td>

</tr>

<tr>

<td class="tabdata">rol</td>

<td class="tabdata">Varchar(150)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Almacena los roles (nombre) separados por coma (,)</td>

</tr>

<tr>

<td class="tabdata">salt</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contiene 32 caracteres alfanuméricos generados aleatoriamente, que se agregan a la contraseña para agregar mayor complejidad a esta</td>

</tr>

<tr>

<td class="tabdata">reset_token</td>

<td class="tabdata">Varchar(40)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Token que se envia al usuario cuando quiere reestablecer su contraseña, contiene 16 caracteres alfanuméricos aleatorios</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece el usuario</td>

</tr>

<tr>

<td class="tabdata">procesos</td>

<td class="tabdata">Varchar(150)</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NULL</td>

<td class="tabdata">Almacena los procesos (id) separados por coma (,) sobre lo</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_usuario_backend</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_usuario_backend_cuenta1</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene los usuarios que tienen acceso al modulo BackEnd</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{C4EC5165-1462-4B0E-A607-3D60044409B7}" class="item"><a name="Table_{C4EC5165-1462-4B0E-A607-3D60044409B7}"></a>

<div class="caption1">

usuario_manager

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">usuario_manager</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla</td>

</tr>

<tr>

<td class="tabdata">usuario</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de usuario de autenticación</td>

</tr>

<tr>

<td class="tabdata">password</td>

<td class="tabdata">Varchar(255)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contraseña del usuario (encriptada)</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre de usuario</td>

</tr>

<tr>

<td class="tabdata">apellidos</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Apellidos del usuario</td>

</tr>

<tr>

<td class="tabdata">salt</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Contiene 32 caracteres alfanuméricos generados aleatoriamente, para agregar mayor complejidad a la contraseña</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_usuario_manager</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene los usuarios que tienen acceso al modulo Manager</td>

</tr>

</tbody>

</table>

</div>

<div id="Table_{3D7802C3-C1EB-4DF4-8600-9B5F42B5D783}" class="item"><a name="Table_{3D7802C3-C1EB-4DF4-8600-9B5F42B5D783}"></a>

<div class="caption1">

widget

</div>

<div class="caption2">

General Info

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Caption</td>

<td class="tabdata" width="80%">widget</td>

</tr>

</tbody>

</table>

<div class="caption2">

Entity Properties

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="20%">Table Type</td>

<td class="tabdata" width="80%">InnoDB</td>

</tr>

<tr>

<td class="tabhead" width="20%">Character Set</td>

<td class="tabdata" width="80%">utf8</td>

</tr>

<tr>

<td class="tabhead" width="20%">Row Format</td>

<td class="tabdata" width="80%">Default</td>

</tr>

</tbody>

</table>

<div class="caption2">

Attributes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Key</td>

<td class="tabhead">Attribute Name</td>

<td class="tabhead">Domain</td>

<td class="tabhead">Data Type</td>

<td class="tabhead">Not Null</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Check</td>

<td class="tabhead">Default</td>

<td class="tabhead">Comments</td>

</tr>

<tr>

<td class="tabdata">PK</td>

<td class="tabdata">id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">PK de la tabla (correlativo)</td>

</tr>

<tr>

<td class="tabdata">tipo</td>

<td class="tabdata">Varchar(32)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Tipo de widget</td>

</tr>

<tr>

<td class="tabdata">nombre</td>

<td class="tabdata">Varchar(128)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Nombre del widget</td>

</tr>

<tr>

<td class="tabdata">posicion</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Posición en que se mostrará el widget</td>

</tr>

<tr>

<td class="tabdata">config</td>

<td class="tabdata">Text</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Datos de configuración del widget</td>

</tr>

<tr>

<td class="tabdata">FK</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">Int(10)</td>

<td class="tabdata">YES</td>

<td class="tabdata">NO</td>

<td class="tabdata">NO</td>

<td class="tabdata">Identificador de la cuenta a la que pertenece</td>

</tr>

</tbody>

</table>

<div class="caption2">

Keys

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead" width="10%">Key Type</td>

<td class="tabhead" width="30%">Constraint Name</td>

<td class="tabhead" width="60%">Attributes</td>

</tr>

<tr>

<td class="tabdata" width="10%">PK</td>

<td class="tabdata" width="30%">PK_widget</td>

<td class="tabdata" width="60%">id</td>

</tr>

</tbody>

</table>

<div class="caption2">

Indexes

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabhead">Index Name</td>

<td class="tabhead">Attributes</td>

<td class="tabhead">Unique</td>

<td class="tabhead">Descending</td>

<td class="tabhead">Clustered</td>

</tr>

<tr>

<td class="tabdata">fk_widget_cuenta1</td>

<td class="tabdata">cuenta_id</td>

<td class="tabdata">NO</td>

</tr>

</tbody>

</table>

<div class="caption2">

Comments

</div>

<table class="tabformat" border="0" cellpadding="2" cellspacing="1" width="100%">

<tbody>

<tr>

<td class="tabdata">Contiene la configuración de ciertos artefactos que muestran informacion de una cuenta</td>

</tr>

</tbody>

</table>

</div>