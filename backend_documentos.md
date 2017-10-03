---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/documentos.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$proceso</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos del proceso seleccionado</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['proceso']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos del proceso seleccionado que se envían a la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$data['documentos']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los documentos que tiene un proceso</td>
	</tr>
	<tr class="row4">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Título de la vista</td>
	</tr>
	<tr class="row5">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que se cargará</td>
	</tr>
	<tr class="row6">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row7">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará después de autenticar</td>
	</tr>
	<tr class="row8">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row9">
		<td class="col0">$data['edit']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">bool</td><td class="col3">Indica si se desea editar o no</td>
	</tr>
	<tr class="row10">
		<td class="col0">$documento</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos del documento seleccionado</td>
	</tr>
	<tr class="row11">
		<td class="col0">$documento→Proceso</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos del proceso al que pertenece el documento</td>
	</tr>
	<tr class="row12">
		<td class="col0">$documento→Proceso→cuenta_id</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Identificador de la cuenta a la que pertenece el proceso que tiene el documento</td>
	</tr>
	<tr class="row13">
		<td class="col0">$fecha</td><td class="col1">Variable temporal</td><td class="col2">date</td><td class="col3">Fecha actual</td>
	</tr>
	<tr class="row14">
		<td class="col0">$registro_auditoria</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que tiene los datos para crear el registro de la auditoria</td>
	</tr>
	<tr class="row15">
		<td class="col0">$file_path</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Dirección del archivo que se esta leyendo</td>
	</tr>
	<tr class="row16">
		<td class="col0">$input</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Contenido del archivo importado</td>
	</tr>
</tbody></table>

----

