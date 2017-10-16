---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU02 - Disponibilizar trámite como web service

**Caso de Uso**  Disponibilizar trámite como web service CU02

**Actores**  
- Modelador

**Descripción**  
- El actor “Modelador” debe disponibilizar un trámite como web service para que  sistemas externos puedan iniciarlo a través del API REST de SIMPLE

**Pre-condición** 
- No existe

**Flujo**
<table class="inline">
	<tr class="row1">
		<td class="col0 rightalign">  1.</td><td class="col1">El Modelador accede a la interfaz para marcar el trámite como disponible a través del API REST</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  2.</td><td class="col1">El Modelador configura las variables que pueden ser retornadas por cada tarea del proceso</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.</td><td class="col1">Por último, el modelador expone el trámite como servicio, el cual puede ser visualizado en el catálogo</td>
	</tr>
</table>

**Flujo alternativo**
<table class="inline">
	<tr class="row1">
		<td class="col0 rightalign">  3</td><td class="col1">Se presenta algún problema en la validación de la configuración. El Modelador:</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.1</td><td class="col1">Edita la configuración</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.2</td><td class="col1">Expone el trámite</td>
	</tr>
</table>


**Post-condición** 
- No existe
