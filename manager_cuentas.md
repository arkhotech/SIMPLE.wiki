---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: manager/cuentas.php
<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['cuentas']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">object</td><td class="col3">Contiene los datos de las cuentas que hay en la base de datos</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Contiene el título que se mostrará en la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Contiene la vista que se cargará en la página</td>
	</tr>
	<tr class="row4">
		<td class="col0">$cuenta_id</td><td class="col1">Parámetro de entrada de acción</td><td class="col2">int</td><td class="col3">Parámetro de entrada de acción Editar, que contiene el identificador de la cuenta que se va a editar</td>
	</tr>
	<tr class="row5">
		<td class="col0">$cuenta</td><td class="col1">Variable temporal</td><td class="col2">object</td><td class="col3">Recibe los datos de la cuenta a modificar</td>
	</tr>
	<tr class="row6">
		<td class="col0">$service</td><td class="col1">Variable temporal</td><td class="col2">object</td><td class="col3">Contiene el servicio para obtener la agenda de la cuenta</td>
	</tr>
	<tr class="row7">
		<td class="col0">$data['cuenta']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Recibe los datos de la cuenta a modificar</td>
	</tr>
	<tr class="row8">
		<td class="col0">$data['calendar']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Contiene la agenda de la cuenta</td>
	</tr>
	<tr class="row9">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validacion</td>
	</tr>
	<tr class="row10">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará despues de autenticar</td>
	</tr>
	<tr class="row11">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row12">
		<td class="col0">$cuenta→nombre</td><td class="col1">Propiedad del objeto cuenta</td><td class="col2">string</td><td class="col3">Nombre de la cuenta (<abbr title="Uniform Resource Locator">URL</abbr>)</td>
	</tr>
	<tr class="row13">
		<td class="col0">$cuenta→nombre_largo</td><td class="col1">Propiedad del objeto cuenta</td><td class="col2">string</td><td class="col3">Descripción de la cuenta</td>
	</tr>
	<tr class="row14">
		<td class="col0">$cuenta→mensaje</td><td class="col1">Propiedad del objeto cuenta</td><td class="col2">string</td><td class="col3">Mensaje de Bienvenida a la cuenta</td>
	</tr>
	<tr class="row15">
		<td class="col0">$cuenta→logo</td><td class="col1">Propiedad del objeto cuenta</td><td class="col2">string</td><td class="col3">Logo de la cuenta</td>
	</tr>
</tbody></table>
----

