---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
----
## Programa: backend/formularios.php

<table class="inline">
	<thead>
	<tr class="row0">
		<th class="col0 leftalign"> Nombre Variable                         </th><th class="col1 leftalign"> Descripción                                    </th><th class="col2 leftalign"> Tipo     </th><th class="col3 leftalign"> Representación Lógica                                                                     </th>
	</tr>
	</thead>
	<tbody><tr class="row1">
		<td class="col0 leftalign"> $base_services                          </td><td class="col1 leftalign"> variable privada                               </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Contiene la&nbsp;URL&nbsp;del servicio                                                              </td>
	</tr>
	<tr class="row2">
		<td class="col0 leftalign"> $context                                </td><td class="col1 leftalign"> variable privada                               </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Contiene el método del servicio al que accede                                             </td>
	</tr>
	<tr class="row3">
		<td class="col0 leftalign"> $proceso                                </td><td class="col1 leftalign"> Modelo que se envía a la vista                 </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Datos del proceso seleccionado                                                            </td>
	</tr>
	<tr class="row4">
		<td class="col0 leftalign"> $data['proceso']                        </td><td class="col1 leftalign"> Modelo que se envía a la vista                 </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Datos del proceso seleccionado que se envían a la vista                                   </td>
	</tr>
	<tr class="row5">
		<td class="col0 leftalign"> $data['formularios']                    </td><td class="col1 leftalign"> Modelo que se envía a la vista                 </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Datos de los formularios que tiene un proceso                                             </td>
	</tr>
	<tr class="row6">
		<td class="col0 leftalign"> $proceso→cuenta_id                     </td><td class="col1 leftalign">                                                </td><td class="col2 leftalign"> int      </td><td class="col3 leftalign"> Indicador de la cuenta que contiene el proceso                                            </td>
	</tr>
	<tr class="row7">
		<td class="col0 leftalign"> $respuesta→validacion                  </td><td class="col1 leftalign"> Objeto que se envía como respuesta a la vista  </td><td class="col2 leftalign"> bool     </td><td class="col3 leftalign"> Indica el estado de validación                                                            </td>
	</tr>
	<tr class="row8">
		<td class="col0 leftalign"> $respuesta→redirect                    </td><td class="col1 leftalign"> Objeto que se envía como respuesta a la vista  </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Contiene la <abbr title="Uniform Resource Identifier">URI</abbr> donde se redireccionará despues de autenticar                             </td>
	</tr>
	<tr class="row9">
		<td class="col0 leftalign"> $respuesta→errores                     </td><td class="col1 leftalign"> Objeto que se envía como respuesta a la vista  </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Contiene el mensaje de error que se enviará a la vista                                    </td>
	</tr>
	<tr class="row10">
		<td class="col0 leftalign"> $formulario                             </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Modelo que contiene los datos de un formulario                                            </td>
	</tr>
	<tr class="row11">
		<td class="col0 leftalign"> $formulario→proceso_id                 </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> int      </td><td class="col3 leftalign"> Identificador del proceso al que pertenece el formulario                                  </td>
	</tr>
	<tr class="row12">
		<td class="col0 leftalign"> $formulario→nombre                     </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Nombre del formulario                                                                     </td>
	</tr>
	<tr class="row13">
		<td class="col0 leftalign"> $registro_auditoria                     </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Modelo que tiene los datos para crear el registro de la auditoria                         </td>
	</tr>
	<tr class="row14">
		<td class="col0 leftalign"> $formulario_array['proceso']            </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> arreglo  </td><td class="col3 leftalign"> Datos del proceso al que pertenece el formulario en arreglo                               </td>
	</tr>
	<tr class="row15">
		<td class="col0 leftalign"> $formulario_array['formulario']         </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> arreglo  </td><td class="col3 leftalign"> Datos del formulario en arreglo                                                           </td>
	</tr>
	<tr class="row16">
		<td class="col0 leftalign"> $formulario→Campos                     </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Campos que contiene un formulario                                                         </td>
	</tr>
	<tr class="row17">
		<td class="col0 leftalign"> $campo                                  </td><td class="col1 leftalign"> Variable temporal de ciclo for                 </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Datos de un campo obtenido del grupo de campos que tiene un formulario                    </td>
	</tr>
	<tr class="row18">
		<td class="col0 leftalign"> $campo→documento_id                    </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> int      </td><td class="col3 leftalign"> Identificador del documento al que pertenece el campo                                     </td>
	</tr>
	<tr class="row19">
		<td class="col0 leftalign"> $campo_array                            </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> arreglo  </td><td class="col3 leftalign"> Datos del campo en arreglo                                                                </td>
	</tr>
	<tr class="row20">
		<td class="col0 leftalign"> $formulario→Proceso→cuenta_id         </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> int      </td><td class="col3 leftalign"> Identificador de la cuenta al que pertenece el proceso que tiene el formulario            </td>
	</tr>
	<tr class="row21">
		<td class="col0 leftalign"> $campo→Formulario→Proceso→cuenta_id  </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> int      </td><td class="col3 leftalign"> Identificador de la cuenta al que pertenece el proceso que tiene el campo del formulario  </td>
	</tr>
	<tr class="row22">
		<td class="col0 leftalign"> $data['edit']                           </td><td class="col1 leftalign"> Modelo que se envía a la vista                 </td><td class="col2 leftalign"> bool     </td><td class="col3 leftalign"> Indica si se desea editar o no                                                            </td>
	</tr>
	<tr class="row23">
		<td class="col0 leftalign"> $file_path                              </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Dirección del archivo que se esta leyendo                                                 </td>
	</tr>
	<tr class="row24">
		<td class="col0 leftalign"> $input                                  </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Contenido del archivo importado                                                           </td>
	</tr>
	<tr class="row25">
		<td class="col0 leftalign"> $data                                   </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> arreglo  </td><td class="col3 leftalign"> Contiene los usuarios y grupos de usuarios que se mostrarán en el combobox Pertenece      </td>
	</tr>
	<tr class="row26">
		<td class="col0 leftalign"> $usuarios                               </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Usuarios que se mostrarán en el combobox Pertenece                                        </td>
	</tr>
	<tr class="row27">
		<td class="col0 leftalign"> $idagenda                               </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> int      </td><td class="col3 leftalign"> Identificador de la agenda que se desea obtener                                           </td>
	</tr>
	<tr class="row28">
		<td class="col0 leftalign"> $agenda                                 </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> objeto   </td><td class="col3 leftalign"> Datos de la agenda indicada                                                               </td>
	</tr>
	<tr class="row29">
		<td class="col0 leftalign"> $owner                                  </td><td class="col1 leftalign"> Variable temporal                              </td><td class="col2 leftalign"> string   </td><td class="col3 leftalign"> Usuario o grupo de usuario seleccionado, indica a quien pertenece la agenda               </td>
	</tr>
</tbody></table>

----

