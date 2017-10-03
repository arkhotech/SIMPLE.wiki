---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/gestion.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['widgets']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los widgets que tiene la cuenta y son enviados a la vista</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Titulo de la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que cargará</td>
	</tr>
	<tr class="row4">
		<td class="col0">$tipo</td><td class="col1">Parámetro recibido por el método</td><td class="col2">string</td><td class="col3">Tipo de widget que se va a crear</td>
	</tr>
	<tr class="row5">
		<td class="col0">$widget</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo para manejar un widget</td>
	</tr>
	<tr class="row6">
		<td class="col0">$widget→nombre</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre del widget</td>
	</tr>
	<tr class="row7">
		<td class="col0">$widget→tipo</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Tipo de widget</td>
	</tr>
	<tr class="row8">
		<td class="col0">$widget→cuenta_id</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Cuenta a la que pertenece un widget</td>
	</tr>
	<tr class="row9">
		<td class="col0">$cuenta</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos de la cuenta actual</td>
	</tr>
	<tr class="row10">
		<td class="col0">$widget_id</td><td class="col1">Parámetro recibido por el método</td><td class="col2">int</td><td class="col3">Identificador del widget que se desea obtener</td>
	</tr>
	<tr class="row11">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row12">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará después de autenticar</td>
	</tr>
	<tr class="row13">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
</tbody></table>

----

