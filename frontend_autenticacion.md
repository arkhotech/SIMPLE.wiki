---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: frontend/autenticacion.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$authConfig</td><td class="col1">Variable protegida de la clase</td><td class="col2">arreglo</td><td class="col3">Arreglo que tiene los datos de configuración para conectarse con ClaveUnica</td>
	</tr>
	<tr class="row2">
		<td class="col0">$redirectlogin</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Almacena la <abbr title="Uniform Resource Locator">URL</abbr> donde direccionará luego de autenticar con ClaveUnica</td>
	</tr>
	<tr class="row3">
		<td class="col0">$flow</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Objeto que maneja la conexión con ClaveUnica</td>
	</tr>
	<tr class="row4">
		<td class="col0">$token</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Token obtenido en el callback</td>
	</tr>
	<tr class="row5">
		<td class="col0">$infoPersonal</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Informacion del usuario que se conecta con ClaveUnica</td>
	</tr>
	<tr class="row6">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que cargará</td>
	</tr>
	<tr class="row7">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row8">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará despues de autenticar</td>
	</tr>
	<tr class="row9">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row10">
		<td class="col0">$data['redirect']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Locator">URL</abbr> de redirección enviado a la vista</td>
	</tr>
	<tr class="row11">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Título que tendrá la vista</td>
	</tr>
	<tr class="row12">
		<td class="col0">$usuario</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos del usuario</td>
	</tr>
	<tr class="row13">
		<td class="col0">$usuario→usuario</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Username ingresado en la vista</td>
	</tr>
	<tr class="row14">
		<td class="col0">$usuario→nombres</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre de la persona ingresado en la vista</td>
	</tr>
	<tr class="row15">
		<td class="col0">$usuario→apellido_paterno</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Apellido paterno de la persona ingresado en la vista</td>
	</tr>
	<tr class="row16">
		<td class="col0">$usuario→apellido_materno</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Apellido materno de la persona ingresado en la vista</td>
	</tr>
	<tr class="row17">
		<td class="col0">$usuario→email</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Correo electrónico de la persona ingresado en la vista</td>
	</tr>
	<tr class="row18">
		<td class="col0">$usuario→reset_token</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Token que se envía para recuperar contraseña</td>
	</tr>
	<tr class="row19">
		<td class="col0">$cuenta</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos de la cuenta del dominio (manager)</td>
	</tr>
	<tr class="row20">
		<td class="col0">$random</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Cadena de 16 caracteres generados aleatoriamente</td>
	</tr>
	<tr class="row21">
		<td class="col0">$autorizacion</td><td class="col1">Variable temporal</td><td class="col2">bool</td><td class="col3">Indica si el acceso del usuario es válido</td>
	</tr>
</tbody></table>

----

