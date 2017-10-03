---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU015 - AUTENTICAR USUARIO BACKEND

**Caso de Uso**  Autenticar Usuario BackEnd CU015

**Actores**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

**Reglas de Negocio**

*  Las credenciales se validan en la tabla "usuario_backend"

*  Dependiendo de el o los roles que tenga el usuario autenticado, se le mostrarán los items del menús superior, tal como se indica en el siguiente recuadro:
<table class="inline">
	<thead>
	<tr class="row0">
		<td class="col0" colspan="2"></td><th class="col2 centeralign" colspan="7">  Menú Superior  </th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0" colspan="2"></td><td class="col2 centeralign">  Agenda  </td><td class="col3 centeralign">  Modelador de Proceso  </td><td class="col4 centeralign">  Seguimiento  </td><td class="col5 centeralign">  Gestión  </td><td class="col6 centeralign">  Auditoria  </td><td class="col7 centeralign">  <abbr title="Application Programming Interface">API</abbr>  </td><td class="col8 centeralign">  Configuración  </td>
	</tr>
	<tr class="row2">
		<th class="col0 centeralign" rowspan="9">  Roles  </th><td class="col1">super</td><td class="col2 centeralign">  X  </td><td class="col3 centeralign">  X  </td><td class="col4 centeralign">  X  </td><td class="col5 centeralign">  X  </td><td class="col6 centeralign">  X  </td><td class="col7 centeralign">  X  </td><td class="col8 centeralign">  X  </td>
	</tr>
	<tr class="row3">
		<td class="col0">modelamiento</td><td class="col1"> </td><td class="col2 centeralign">  X  </td><td class="col3"> </td><td class="col4"> </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
	<tr class="row4">
		<td class="col0">seguimiento</td><td class="col1"> </td><td class="col2"> </td><td class="col3 centeralign">  X  </td><td class="col4"> </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
	<tr class="row5">
		<td class="col0">operacion</td><td class="col1"> </td><td class="col2"> </td><td class="col3 centeralign">  X  </td><td class="col4"> </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
	<tr class="row6">
		<td class="col0">gestion</td><td class="col1"> </td><td class="col2"> </td><td class="col3"> </td><td class="col4 centeralign">  X  </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
	<tr class="row7">
		<td class="col0">reportes</td><td class="col1"> </td><td class="col2"> </td><td class="col3"> </td><td class="col4 centeralign">  X  </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
	<tr class="row8">
		<td class="col0">desarrollo</td><td class="col1"> </td><td class="col2"> </td><td class="col3"> </td><td class="col4"> </td><td class="col5"> </td><td class="col6 centeralign">  X  </td><td class="col7"> </td>
	</tr>
	<tr class="row9">
		<td class="col0">configuracion</td><td class="col1"> </td><td class="col2"> </td><td class="col3"> </td><td class="col4"> </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
	<tr class="row10">
		<td class="col0">agenda</td><td class="col1 centeralign">  X  </td><td class="col2"> </td><td class="col3"> </td><td class="col4"> </td><td class="col5"> </td><td class="col6"> </td><td class="col7"> </td>
	</tr>
</tbody></table>

**Post-condición**  Se guarda el ID de usuario en sesión y queda autenticado

**Propósito	**  Autenticar al usuario

**Resumen	**  El actor ingresa su usuario y contraseña para autenticarse

