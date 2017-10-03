---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/cuentas.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['usuario']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los grupos de usuarios que tiene la cuenta</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Título de la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que se cargará</td>
	</tr>
	<tr class="row4">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row5">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará después de autenticar</td>
	</tr>
	<tr class="row6">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row7">
		<td class="col0">$usuario</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo usuario que maneja los datos del usuario</td>
	</tr>
	<tr class="row8">
		<td class="col0">$usuario→password</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Contraseña del usuario backend</td>
	</tr>
</tbody></table>

----

