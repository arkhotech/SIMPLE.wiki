---
# Unidad de Gobierno Digital
[ir al inicio](Home)
---
    CASO DE USO CU049 - CREAR FORMULARIO

**Caso de Uso	**  Crear Formulario CU049

**Actores	**  Usuario BackEnd

**Referencias**  

**Pre-condición** 

*  El actor debe estar autenticado ([CU015](cu015_autenticar_usuario_backend))

*  El actor debe tener el(los) rol(es) "modelamiento" y/o "super"

*  Se debe ejecutar el caso de uso Obtener Formularios ([CU048](cu048_obtener_formularios))

**Reglas de Negocio**

*  Los datos se insertan en la tabla "formulario"

*  Un formulario pertenece a un Proceso

*  Un formulario tiene uno a mas Campos

*  Un formulario tiene uno a mas Pasos

**Post-condición**  Se crea un formulario para el proceso actual

**Propósito	**  Crear un formulario para el proceso actual

**Resumen	**  Permite crea un formulario para el proceso actual

