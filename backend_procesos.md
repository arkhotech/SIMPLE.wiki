---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/procesos.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0">Nombre Variable</th><th class="col1">Descripción</th><th class="col2">Tipo</th><th class="col3">Representación Lógica</th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0">$data['procesos']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos del proceso que son enviados a la vista</td>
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
		<td class="col0">$proceso→nombre</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre del proceso</td>
	</tr>
	<tr class="row6">
		<td class="col0">$proceso→cuenta_id</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador de la cuenta a la cual pertenece el proceso</td>
	</tr>
	<tr class="row7">
		<td class="col0">$proceso→width</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Ancho del diseñador de proceso</td>
	</tr>
	<tr class="row8">
		<td class="col0">$proceso→height</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Largo del diseñador de proceso</td>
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
		<td class="col0">$fecha</td><td class="col1">Variable temporal</td><td class="col2">date</td><td class="col3">fecha actual</td>
	</tr>
	<tr class="row13">
		<td class="col0">$registro_auditoria</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que tiene los datos para crear el registro de la auditoria</td>
	</tr>
	<tr class="row14">
		<td class="col0">$proceso_array['proceso']</td><td class="col1">Variable temporal</td><td class="col2">arreglo</td><td class="col3">Datos proceso en arreglo</td>
	</tr>
	<tr class="row15">
		<td class="col0">$tarea</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que maneja los datos de la tarea</td>
	</tr>
	<tr class="row16">
		<td class="col0">$tarea→proceso_id</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador del proceso al cual pertenece la tarea</td>
	</tr>
	<tr class="row17">
		<td class="col0">$tarea→identificador</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Identificador de la tarea entregado en la vista</td>
	</tr>
	<tr class="row18">
		<td class="col0">$tarea→nombre</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Nombre de la tarea</td>
	</tr>
	<tr class="row19">
		<td class="col0">$tarea→posx</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Posición de la tarea en el eje X del diseñador de procesos</td>
	</tr>
	<tr class="row20">
		<td class="col0">$tarea→posy</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Posición de la tarea en el eje Y del diseñador de procesos</td>
	</tr>
	<tr class="row21">
		<td class="col0">$data['tarea']</td><td class="col1">Modelo que se envía a la vista</td><td class="col2">objeto</td><td class="col3">Datos de la tarea enviados a la vista</td>
	</tr>
	<tr class="row22">
		<td class="col0">$tarea_origen</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador de la tarea origen de la conexión</td>
	</tr>
	<tr class="row23">
		<td class="col0">$tarea_destino</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador de la tarea de destino de la conexión</td>
	</tr>
	<tr class="row24">
		<td class="col0">$tipo</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Tipo de conexión</td>
	</tr>
	<tr class="row25">
		<td class="col0">$conexion</td><td class="col1">Variable temporal</td><td class="col2">objeto</td><td class="col3">Modelo que maneja los datos de una conexión</td>
	</tr>
	<tr class="row26">
		<td class="col0">$conexion→tarea_id_origen</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador de la tarea origen de la conexión</td>
	</tr>
	<tr class="row27">
		<td class="col0">$conexion→tarea_id_destino</td><td class="col1">Variable temporal</td><td class="col2">int</td><td class="col3">Identificador de la tarea de destino de la conexión</td>
	</tr>
	<tr class="row28">
		<td class="col0">$conexion→tipo=$tipo</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Tipo de conexión</td>
	</tr>
	<tr class="row29">
		<td class="col0">$file_path</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Dirección del archivo que se esta leyendo</td>
	</tr>
	<tr class="row30">
		<td class="col0">$input</td><td class="col1">Variable temporal</td><td class="col2">string</td><td class="col3">Contenido del archivo importado</td>
	</tr>
</tbody></table>

----

