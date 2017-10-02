---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU072 - CREAR AGENDA

**Caso de Uso	**  Crear Agenda CU072

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Agendas ([CU069](cu070_obtener_agendas))

**Reglas de Negocio**

*  Los datos se ingresan al microservicio de Agenda

*  Se debe indicar los siguientes datos:
    * Nombre de la agenda
    * Usuario o grupo de usuarios al que pertenece
    * Franja horaria, establece los bloques de horas y días en los cuales habrá disponibilidad en la agenda. Puede existir mas de una franja
    * Ignorar días feriados, permite omitir la configuración global de feriados, así un día feriado sería tratado como un día normal
    * Tiempo de atención, establece la duración de cada “cita”
    * Concurrencia, permite agregar el concepto de ventanillas, donde una agenda a una misma hora, podría ser atendida por múltiples personas. Si la agenda pertenece a una sola persona, el valor debe ser 1
    * Tiempo mínimo de cancelación, es el tiempo mínimo, en horas, que debe considerarse para hacer una cancelación de una cita

**Post-condición**  Se crea una agenda para el sitio (cuenta) que se está configurando

**Propósito	**  Crear una agenda para el sitio (cuenta) que se está configurando

**Resumen	**  Permite crear una agenda para el sitio (cuenta) que se está configurando

