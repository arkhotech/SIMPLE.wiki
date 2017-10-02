---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU071 - BUSCAR AGENDAS

**Caso de Uso	**  Buscar Agendas CU071

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "agenda" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Agendas ([CU069](cu070_obtener_agendas))

**Reglas de Negocio**

*  Los datos se obtienen del microservicio de Agenda

*  El servicio recibe los siguientes parámetros por GET:
    * text, el texto por el que se realiza la búsqueda
    * page, la página a mostrar
    * records, la cantidad de registros por página que mostrará

*  Se buscará por nombre de agenda y grupos de usuarios al que pertenece
    

**Post-condición**  Se obtienen las agendas asociadas al sitio, según el filtro ingresado

**Propósito	**  Obtener las agendas asociadas al sitio, según el filtro ingresado

**Resumen	**  Permite obtener las agendas asociadas al sitio que se está configurando, según el filtro ingresado 

