---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/agendas.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$base_services</td><td class="col1">variable privada</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Locator">URL</abbr> del servicio</td>
	</tr>
	<tr class="row2">
		<td class="col0">$context</td><td class="col1">variable privada</td><td class="col2">string</td><td class="col3">Contiene el método del servicio al que accede</td>
	</tr>
	<tr class="row3">
		<td class="col0">$records</td><td class="col1">variable privada</td><td class="col2">string</td><td class="col3">Cantidad de registros a mostrar por página</td>
	</tr>
	<tr class="row4">
		<td class="col0">$cuenta</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos de la cuenta actual</td>
	</tr>
	<tr class="row5">
		<td class="col0">$service</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo para manejar un servicio</td>
	</tr>
	<tr class="row6">
		<td class="col0">$agendaTemplate</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Agendas retornados por el servicio</td>
	</tr>
	<tr class="row7">
		<td class="col0">$total_registros</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Indica la cantidad de registro que retorna el servicio</td>
	</tr>
	<tr class="row8">
		<td class="col0">$datos</td><td class="col1">Variable temporal</td><td class="col2">arreglo</td><td class="col3">Arreglo que almacena los datos de los calendarios</td>
	</tr>
	<tr class="row9">
		<td class="col0">$pagina_hasta</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Indica la cantidad de calendarios que retorna el servicio</td>
	</tr>
	<tr class="row10">
		<td class="col0">$pagina</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Indica la página actual</td>
	</tr>
	<tr class="row11">
		<td class="col0">$registros</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad de registros a mostrar por página</td>
	</tr>
	<tr class="row12">
		<td class="col0">$uri</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3"><abbr title="Uniform Resource Identifier">URI</abbr> final que se envía la servicio</td>
	</tr>
	<tr class="row13">
		<td class="col0">$response</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos retornados por el servicio</td>
	</tr>
	<tr class="row14">
		<td class="col0">$num_paginas</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad máxima de páginas a mostrar</td>
	</tr>
	<tr class="row15">
		<td class="col0">$inicio</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Indica desde que registro debe mostrar en la página</td>
	</tr>
	<tr class="row16">
		<td class="col0">$finreg</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Indica hasta que registro debe mostrar en la página</td>
	</tr>
	<tr class="row17">
		<td class="col0">$total_paginas</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cantidad total de páginas a mostrar</td>
	</tr>
	<tr class="row18">
		<td class="col0">$data['agendas']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los calendarios enviado a la vista</td>
	</tr>
	<tr class="row19">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Titulo de la vista</td>
	</tr>
	<tr class="row20">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">vista que mostrará cargará</td>
	</tr>
	<tr class="row21">
		<td class="col0">$paginador['total_paginas']</td><td class="col1">Variable temporal del paginador</td><td class="col2">int</td><td class="col3">Cantidad total de páginas a mostrar</td>
	</tr>
	<tr class="row22">
		<td class="col0">$paginador['pagina']</td><td class="col1">Variable temporal del paginador</td><td class="col2">int</td><td class="col3">Indica la página actual</td>
	</tr>
	<tr class="row23">
		<td class="col0">$paginador['total_registros']</td><td class="col1">Variable temporal del paginador</td><td class="col2">int</td><td class="col3">Indica la cantidad de registro que retorna el servicio</td>
	</tr>
	<tr class="row24">
		<td class="col0">$paginador['registros']</td><td class="col1">Variable temporal del paginador</td><td class="col2">int</td><td class="col3">Cantidad de registros a mostrar por página</td>
	</tr>
	<tr class="row25">
		<td class="col0">$paginador['inicio']</td><td class="col1">Variable temporal del paginador</td><td class="col2">int</td><td class="col3">Indica desde que registro debe mostrar en la página</td>
	</tr>
	<tr class="row26">
		<td class="col0">$data['paginador']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Paginador enviado a la vista</td>
	</tr>
	<tr class="row27">
		<td class="col0">$data['nuevo']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">bool</td><td class="col3">Indica si se desea crear una agenda</td>
	</tr>
	<tr class="row28">
		<td class="col0">$search</td><td class="col1">Parámetro de entrada</td><td class="col2">string</td><td class="col3">Contiene el filtro de búsqueda</td>
	</tr>
	<tr class="row29">
		<td class="col0">$data['title_form']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Titulo de la vista</td>
	</tr>
	<tr class="row30">
		<td class="col0">$data['editar']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">bool</td><td class="col3">Indica si se desea editar una agenda</td>
	</tr>
	<tr class="row31">
		<td class="col0">$data['id']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">int</td><td class="col3">Identificador de la agenda que se desea eliminar</td>
	</tr>
	<tr class="row32">
		<td class="col0">$data['nombre']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Nombre de la agenda que se desea eliminar</td>
	</tr>
	<tr class="row33">
		<td class="col0">$data['pertenece']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Usuario o grupo de usuarios al que pertenece la agenda</td>
	</tr>
</tbody></table>

----

