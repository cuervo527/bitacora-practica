# Bitacora de practica - Semana 10

## Nombre del estudiante

Francisco Grisales

## Objetivo del sistema evaluado

Validar registros de produccion rural mostrando mensajes claros de error, advertencia y exito, y comparar el resultado esperado con el resultado obtenido para confirmar que el sistema cumple su objetivo.

## Registro de acciones

| Nº | Accion realizada | Dato ingresado | Resultado esperado | Resultado obtenido | Interpretacion |
|---|---|---|---|---|---|
| 1 | Abrir el proyecto en VS Code | No aplica | Ver archivos organizados | El proyecto se abrio correctamente y los archivos estan disponibles. | El entorno esta listo para ejecutar la practica. |
| 2 | Ejecutar index.html | No aplica | Pagina cargada correctamente | La pagina se cargo correctamente en el navegador. | La aplicacion funciona y puede iniciar pruebas. |
| 3 | Revisar consola | No aplica | Sin errores en rojo | No se encontraron errores en la consola del navegador. | El sistema web esta estable y no hay errores tecnicos visibles. |
| 4 | Probar dato valido | Leche, 12, litros, Ana, fecha actual | Exito: Registro valido | Exito: Registro valido. | El registro es valido y el sistema reconoce que cumple los criterios. |
| 5 | Probar campo vacio | Producto vacio | Error: completar todos los campos | Error: completar todos los campos. | El sistema exige todos los datos antes de procesar el registro. |
| 6 | Probar texto en cantidad | abc | Error: numero valido | Error: numero valido en cantidad. | El sistema detecta que la cantidad debe ser un numero valido. |
| 7 | Probar cantidad negativa | -5 | Error: no puede ser negativa | Error: la cantidad no puede ser negativa. | El sistema rechaza valores negativos porque no representan una produccion valida. |
| 8 | Probar cantidad cero | 0 | Advertencia: cantidad registrada es cero | Advertencia: la cantidad registrada es cero. | El sistema permite el registro, pero recomienda confirmar si el valor cero es correcto. |
| 9 | Probar cantidad muy alta | 99999 | Advertencia: inusualmente alta | Advertencia: cantidad inusualmente alta. | El sistema identifica valores excesivamente altos y sugiere revisar la informacion. |
| 10 | Repetir pruebas despues de mejorar | Varios casos | Mayor numero de casos cumplidos | Se modifico el codigo para que ahora los casos guiados cumplan con los mensajes esperados. | La mejora permitio obtener salidas mas especificas y validar el objetivo funcional. |

## Mensajes interpretados

1. Mensaje observado: Error: completar todos los campos.
   - Interpretacion: El formulario no permite continuar porque falta informacion en uno o varios campos obligatorios, por eso el registro debe corregirse antes de enviar.

2. Mensaje observado: Advertencia: la cantidad registrada es cero.
   - Interpretacion: El sistema acepta el registro, pero alerta que la cantidad es cero para que el usuario revise si ese valor es correcto antes de confirmarlo.

## Validacion del objetivo

- ¿El sistema cumple su objetivo funcional? ¿Por que?
  - Si, el sistema cumple su objetivo funcional porque ahora valida los datos de entrada, distingue entre error, advertencia y exito, y muestra mensajes claros que permiten interpretar si el registro es valido.
- ¿Que salida fue mas clara?
  - La salida mas clara fue "Error: completar todos los campos", porque indica exactamente la causa del bloqueo.
- ¿Que salida necesitaba mejora?
  - La salida que necesitaba mejora era la validacion de cantidad no numerica, porque antes el sistema no detectaba cuando el usuario ingresaba texto en lugar de un numero.

## Conclusion breve

Al observar los resultados y mejorar el codigo, aprendi que la claridad en los mensajes es clave para que el usuario entienda por que un registro se acepta o se rechaza. Identificar errores en la validacion de datos y convertirlos en mensajes especificos ayuda a comparar correctamente el resultado esperado con el obtenido. Tambien fue importante interpretar las advertencias como registros que se permiten pero que necesitan revision adicional. Finalmente, validar el objetivo funcional significa asegurarse de que el sistema no solo opere, sino que sus salidas sean utiles y comprensibles.
