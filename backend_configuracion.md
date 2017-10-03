---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/configuracion.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['grupos_usuarios']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los grupos de usuarios que tiene la cuenta</td>
	</tr>
	<tr class="row2">
		<td class="col0">$data['title']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Título de la vista</td>
	</tr>
	<tr class="row3">
		<td class="col0">$data['content']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">string</td><td class="col3">Vista que se cargará</td>
	</tr>
	<tr class="row4">
		<td class="col0">$grupo_usuarios_id</td><td class="col1">Parámetro de entrada</td><td class="col2">int</td><td class="col3">Identificador del grupo de usuario que se desea editar</td>
	</tr>
	<tr class="row5">
		<td class="col0">$grupo_usuarios</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos del grupo de usuarios que se desea editar</td>
	</tr>
	<tr class="row6">
		<td class="col0">$data['grupo_usuarios']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos del grupo de usuarios enviados a la vista</td>
	</tr>
	<tr class="row7">
		<td class="col0">$grupo_usuarios→nombre</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre del grupo de usuario</td>
	</tr>
	<tr class="row8">
		<td class="col0">$grupo_usuarios→cuenta_id</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Identificador de la cuenta a la que pertenece el grupo de usuarios</td>
	</tr>
	<tr class="row9">
		<td class="col0">$respuesta→validacion</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">bool</td><td class="col3">Indica el estado de validación</td>
	</tr>
	<tr class="row10">
		<td class="col0">$respuesta→redirect</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará despues de autenticar</td>
	</tr>
	<tr class="row11">
		<td class="col0">$respuesta→errores</td><td class="col1">Objeto que se envía como respuesta a la vista</td><td class="col2">string</td><td class="col3">Contiene el mensaje de error que se enviará a la vista</td>
	</tr>
	<tr class="row12">
		<td class="col0">$data['usuarios']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de los grupos de usuarios que tiene la cuenta</td>
	</tr>
	<tr class="row13">
		<td class="col0">$usuario_id</td><td class="col1">Parámetro de entrada</td><td class="col2">int</td><td class="col3">Identificador del usuario que se desea editar</td>
	</tr>
	<tr class="row14">
		<td class="col0">$usuario</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos del usuarios que se desea editar</td>
	</tr>
	<tr class="row15">
		<td class="col0">$usuario→nombres</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre del usuario</td>
	</tr>
	<tr class="row16">
		<td class="col0">$usuario→apellido_paterno</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Apellido paterno del usuario</td>
	</tr>
	<tr class="row17">
		<td class="col0">$usuario→apellido_materno</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Apellido materno del usuario</td>
	</tr>
	<tr class="row18">
		<td class="col0">$usuario→email</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Correo electrónico del usuario</td>
	</tr>
	<tr class="row19">
		<td class="col0">$usuario→vacaciones</td><td class="col1">Variable temporal</td><td class="col2">bool</td><td class="col3">Si el usuario no esta disponible</td>
	</tr>
	<tr class="row20">
		<td class="col0">$usuario→Etapas</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Tramites en los que participa un usuario</td>
	</tr>
	<tr class="row21">
		<td class="col0">$data['procesos']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">arreglo</td><td class="col3">Procesos a en los que puede participar un usuario</td>
	</tr>
	<tr class="row22">
		<td class="col0">$usuario→rol</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Rol o roles del usuario separados por coma</td>
	</tr>
	<tr class="row23">
		<td class="col0">$usuario→procesos </td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Proceso o procesos del usuario separados por coma</td>
	</tr>
	<tr class="row24">
		<td class="col0">$plantilla</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos de la configuración de la plantilla</td>
	</tr>
	<tr class="row25">
		<td class="col0">$plantilla_id</td><td class="col1">Parámetro de entrada</td><td class="col2">int</td><td class="col3">Identificador de la plantilla que se desea editar</td>
	</tr>
	<tr class="row26">
		<td class="col0">$ctahascfg</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Datos de la configuración de la cuenta</td>
	</tr>
</tbody></table>

----

