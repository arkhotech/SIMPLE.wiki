---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/seguimiento.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['procesos']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los procesos que son enviados a la vista</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Titulo de la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que cargará</td>
	</tr>
	<tr class="row4">
		<td class="col0">$proceso</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que maneja los datos del proceso</td>
	</tr>
	<tr class="row5">
		<td class="col0">$reportes</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que maneja los datos de un reporte</td>
	</tr>
	<tr class="row6">
		<td class="col0">$data['rol']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Rol o roles del usuario</td>
	</tr>
	<tr class="row7">
		<td class="col0">$data['edit']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">bool</td><td class="col3">Indica si se desea editar o no</td>
	</tr>
	<tr class="row8">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row9">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará después de autenticar</td>
	</tr>
	<tr class="row10">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row11">
		<td class="col0">$reporte→nombre </td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre del reporte</td>
	</tr>
	<tr class="row12">
		<td class="col0">$reporte→campos </td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Conjunto de campos que contiene un reporte</td>
	</tr>
	<tr class="row13">
		<td class="col0">$reporte→Proceso→cuenta_id</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador de la cuenta a la que pertenece la cuenta que contiene el reporte</td>
	</tr>
	<tr class="row14">
		<td class="col0">$tramites_completos</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad de tramites realizados del proceso</td>
	</tr>
	<tr class="row15">
		<td class="col0">$tramites_vencidos</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad de tramites vencidos del proceso</td>
	</tr>
	<tr class="row16">
		<td class="col0">$tramites_pendientes</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad de tramites finalizados del proceso</td>
	</tr>
	<tr class="row17">
		<td class="col0">$etapas_cantidad</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad de etapas que tiene un trámite del proceso</td>
	</tr>
	<tr class="row18">
		<td class="col0">$promedio_tramite</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad de tramites realizados del proceso</td>
	</tr>
	<tr class="row19">
		<td class="col0">$created_at_desde</td><td class="col1">Variable temporal</td><td class="col2">date</td><td class="col3">Fecha de inicio que abarca el reporte</td>
	</tr>
	<tr class="row20">
		<td class="col0">$created_at_hasta</td><td class="col1">Variable temporal</td><td class="col2">date</td><td class="col3">Fecha de fin que abarca el reporte</td>
	</tr>
	<tr class="row21">
		<td class="col0">$formato</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Indica si se va a descargar en formato xls o pdf</td>
	</tr>
</tbody></table>

----

