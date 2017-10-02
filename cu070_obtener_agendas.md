---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU070 - OBTENER AGENDAS

**Caso de Uso	**  Obtener Agendas CU070

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "agenda" y/o "super"

**Reglas de Negocio**

*  Los datos se obtienen del microservicio de Agenda

*  El servicio recibe los siguientes parámetros:
    * appkey, es el token que tiene el sistema SIMPLE
    * domain, es el dominio del sitio (cuenta)
    

**Post-condición**  Se obtienen las agendas asociadas al sitio

**Propósito	**  Obtener las agendas asociadas al sitio

**Resumen	**  Permite obtener las agendas asociadas al sitio que se está configurando

