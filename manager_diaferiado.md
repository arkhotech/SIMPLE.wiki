---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: manager/diaferiado.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Contiene el título que se mostrará en la vista</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Contiene la vista que se cargará en la página</td>
	</tr>
	<tr class="row3">
		<td class="col0">$base_services</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3"><abbr title="Uniform Resource Locator">URL</abbr> base del microservicio de agendas</td>
	</tr>
	<tr class="row4">
		<td class="col0">$context</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Contexto de aplicación del servicio de agendas</td>
	</tr>
	<tr class="row5">
		<td class="col0">$code</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Código respondido por el microservicio de agenda</td>
	</tr>
	<tr class="row6">
		<td class="col0">$mensaje</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Mensaje respondido por el microservicio de agenda</td>
	</tr>
	<tr class="row7">
		<td class="col0">$uri</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3"><abbr title="Uniform Resource Identifier">URI</abbr> del servicio de agenda que para consultar los días feriados</td>
	</tr>
	<tr class="row8">
		<td class="col0">$response</td><td class="col1">Variable temporal</td><td class="col2">object</td><td class="col3">Días feriados entregados por el servicio agenda</td>
	</tr>
	<tr class="row9">
		<td class="col0">$item→date_dayoff</td><td class="col1">Variable de ciclo foreach</td><td class="col2">string</td><td class="col3">Fecha de día feriado</td>
	</tr>
	<tr class="row10">
		<td class="col0">$item→name</td><td class="col1">Variable de ciclo foreach</td><td class="col2">string</td><td class="col3">Nombre de día feriado</td>
	</tr>
	<tr class="row11">
		<td class="col0">$item→id</td><td class="col1">Variable de ciclo foreach</td><td class="col2">string</td><td class="col3">Identificador del día feriado</td>
	</tr>
	<tr class="row12">
		<td class="col0">$fecha</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre de día feriado a agregar</td>
	</tr>
	<tr class="row13">
		<td class="col0">$name</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Fecha de día feriado a agregar</td>
	</tr>
	<tr class="row14">
		<td class="col0">$data['selecciono']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Indica si se seleccionó un día para eliminarlo</td>
	</tr>
	<tr class="row15">
		<td class="col0">$err</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Mensaje de error capturado</td>
	</tr>
</tbody></table>

----

