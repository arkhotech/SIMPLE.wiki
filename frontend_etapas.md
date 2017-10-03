---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: frontend/etapas.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$buscar</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Filtro de la búsqueda ingresado en la vista</td>
	</tr>
	<tr class="row2">
		<td class="col0">$orderby</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Orden de los datos ingresado en la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$rowetapas</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Etapas pendientes del trámite</td>
	</tr>
	<tr class="row4">
		<td class="col0">$resultotal</td><td class="col1">Variable temporal</td><td class="col2">bool</td><td class="col3">Indica si la búsqueda obtiene resultados</td>
	</tr>
	<tr class="row5">
		<td class="col0">$data['etapas']</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Etapas pendientes del trámite enviados a la vista</td>
	</tr>
	<tr class="row6">
		<td class="col0">$data['buscar']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Filtro de la búsqueda enviada a la vista</td>
	</tr>
	<tr class="row7">
		<td class="col0">$data['orderby']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Filtro de la búsqueda ingresado en la vista</td>
	</tr>
	<tr class="row8">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Título de la vista</td>
	</tr>
	<tr class="row9">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que cargará</td>
	</tr>
	<tr class="row10">
		<td class="col0">$config</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Links de la paginación enviado a la vista</td>
	</tr>
	<tr class="row11">
		<td class="col0">$data['procesos']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los procesos disponibles enviados a la vista</td>
	</tr>
	<tr class="row12">
		<td class="col0">$data['links']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Links de la paginación enviado a la vista</td>
	</tr>
	<tr class="row13">
		<td class="col0">$etapa</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos de la etapa que se desea ejecutar</td>
	</tr>
	<tr class="row14">
		<td class="col0">$etapa_id</td><td class="col1">Variable de ingreso</td><td class="col2">int</td><td class="col3">Identificador de la etapa que se desea obtener</td>
	</tr>
	<tr class="row15">
		<td class="col0">$etapa→usuario_id</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador del usuario de la etapa</td>
	</tr>
	<tr class="row16">
		<td class="col0">$etapa→pendiente</td><td class="col1">Variable temporal</td><td class="col2">bool</td><td class="col3">Indica si la etapa aun no lo realiza el usuario</td>
	</tr>
	<tr class="row17">
		<td class="col0">$qs</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Query string obtenido desde la <abbr title="Uniform Resource Locator">URL</abbr></td>
	</tr>
	<tr class="row18">
		<td class="col0">$paso</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Indica la secuencia de la etapa</td>
	</tr>
	<tr class="row19">
		<td class="col0">$formulario</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Contiene el formulario del paso de la etapa</td>
	</tr>
	<tr class="row20">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row21">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará despues de autenticar</td>
	</tr>
	<tr class="row22">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row23">
		<td class="col0">$modo</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Modo de acción 'edicion' o 'visualizacion'</td>
	</tr>
	<tr class="row24">
		<td class="col0">$formulario→Campos</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Datos de los campos de un formulario</td>
	</tr>
	<tr class="row25">
		<td class="col0">$data['tareas_proximas']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Tareas que se deben realizar de la etapa</td>
	</tr>
	<tr class="row26">
		<td class="col0">$agenda</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que maneja los datos de la agenda</td>
	</tr>
	<tr class="row27">
		<td class="col0">$appointments</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Citas que tiene la agenda</td>
	</tr>
</tbody></table>

----

