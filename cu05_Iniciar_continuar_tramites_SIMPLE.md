---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU05 - Iniciar y continuar trámite SIMPLE

**Caso de Uso**  Iniciar y continuar trámite SIMPLE CU05

**Actores**  
- Modelador
- Usuario Simple

**Descripción**  
- El actor “Modelador” configura los permisos entre cuentas en caso de ser necesarios y la o las acciones necesarias para que el proceso pueda iniciar otros procesos de SIMPLE. Luego un usuario de SIMPLE al ejecutar el proceso, gatillo las acciones que inician los otros procesos configurados. 

**Pre-condición** 
- No existe

**Flujo**
<table class="inline">
	<tr class="row1">
		<td class="col0 rightalign">  1.</td><td class="col1">(Modelador) Configura permisos entre cuentas</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  2.</td><td class="col1">(Modelador) Configura las acciones de inicio y continuar</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.</td><td class="col1">(Usuario externo) Ejecuta el trámite</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  4.</td><td class="col1">(Usuario externo) Trámite inicia otro trámite SIMPLE, informando en cual tarea necesita respuesta</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  5.</td><td class="col1">(Usuario externo) Trámite iniciado responde a proceso padre según configuración realizada por el Modelador</td>
	</tr>
</table>

**Flujo alternativo**
- No existe


**Post-condición** 
- No existe
