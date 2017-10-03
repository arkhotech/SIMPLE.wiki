---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/auditoria.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$order</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Recibe el orden enviado por el usuario</td>
	</tr>
	<tr class="row2">
		<td class="col0">$direction</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Recibe la dirección enviada por el usuario</td>
	</tr>
	<tr class="row3">
		<td class="col0">$registros_auditoria</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Recibe los registros de auditoria obtenidos desde la base de datos</td>
	</tr>
	<tr class="row4">
		<td class="col0">$data['registros']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Envía a la vista los registros de auditoria obtenidos desde la base de datos</td>
	</tr>
	<tr class="row5">
		<td class="col0">$data['order']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Orden enviado a la vista</td>
	</tr>
	<tr class="row6">
		<td class="col0">$data['direction']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Dirección enviado a la vista</td>
	</tr>
	<tr class="row7">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Título de la vista</td>
	</tr>
	<tr class="row8">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que mostrará cargará</td>
	</tr>
	<tr class="row9">
		<td class="col0">$registro_auditoria</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Los datos de un registro de auditoria específico</td>
	</tr>
	<tr class="row10">
		<td class="col0">$registro_auditoria→detalles</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Detalles de la auditoria</td>
	</tr>
	<tr class="row11">
		<td class="col0">$registro_auditoria→operacion</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Operación auditada</td>
	</tr>
	<tr class="row12">
		<td class="col0">$detalles['tramite']</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Tramite auditado obtenido de la variable $registro_auditoria→detalles</td>
	</tr>
	<tr class="row13">
		<td class="col0">$detalles['etapa']</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Etapa auditado obtenido de la variable $registro_auditoria→detalles</td>
	</tr>
	<tr class="row14">
		<td class="col0">$detalles['tarea']</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Tarea auditado obtenido de la variable $registro_auditoria→detalles</td>
	</tr>
	<tr class="row15">
		<td class="col0">$detalles['usuario']</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Usuario auditado obtenido de la variable $registro_auditoria→detalles</td>
	</tr>
	<tr class="row16">
		<td class="col0">$data['registro']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Los datos de un registro de auditoria específico enviado a la vista</td>
	</tr>
</tbody></table>

----

