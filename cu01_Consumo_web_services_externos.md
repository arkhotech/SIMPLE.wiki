---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU01 - Consumo web services externos

**Caso de Uso**  Consumo web services externos CU01

**Actores**  
- Modelador
- Sistema externo

**Descripción**  
- El Modelador debe configurar su proceso para comunicarse con web services externos, para esto, dependiendo del tipo de servicio, configura el cliente SOAP o REST y la seguridad asociada, para luego ejecutar el proceso y consumir el servicio

**Pre-condición** 
- No existe

**Flujo**
<table class="inline">
	<tr class="row1">
		<td class="col0 rightalign">  1.</td><td class="col1">Modelador accede a la interfaz para configurar la conexión al web service</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  2.</td><td class="col1">Si el servicio lo requiere, el modelador configura los parámetros de seguridad</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.</td><td class="col1">Modelador ejecuta el proceso comprobando la ejecución exitosa</td>
	</tr>
</table>

**Flujo alternativo**
<table class="inline">
	<tr class="row1">
		<td class="col0 rightalign">  3</td><td class="col1">Modelador accede a la interfaz para configurar la conexión al web service</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.1</td><td class="col1">Si el servicio lo requiere, el modelador configura los parámetros de seguridad</td>
	</tr>
	<tr class="row1">
		<td class="col0 rightalign">  3.2</td><td class="col1">Modelador ejecuta el proceso comprobando la ejecución exitosa</td>
	</tr>
</table>


**Post-condición** 
- No existe
