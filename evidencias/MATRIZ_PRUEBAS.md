# Matriz de pruebas manuales

| ID  | Caso de prueba          | Datos usados                   | Resultado esperado                          | Resultado obtenido                                                                              | ¿Pasó? | Evidencia  |
| --- | ----------------------- | ------------------------------ | ------------------------------------------- | ----------------------------------------------------------------------------------------------- | ------ | ---------- |
| P01 | Enviar formulario vacío | Sin datos                      | Debe mostrar errores en campos obligatorios | El formulario mostró mensajes de error en todos los campos obligatorios y no permitió el envío. | Sí     | Captura 1  |
| P02 | Nombre inválido         | `Ana 123`                      | Debe rechazar números en el nombre          | Se mostró un mensaje indicando que el nombre solo puede contener letras.                        | Sí     | Captura 2  |
| P03 | Documento inválido      | `12A`                          | Debe rechazar letras                        | El sistema rechazó el documento por contener caracteres no numéricos.                           | Sí     | Captura 3  |
| P04 | Edad menor a 13         | `10`                           | Debe rechazar por edad mínima               | El formulario indicó que la edad mínima permitida es 13 años.                                   | Sí     | Captura 4  |
| P05 | Celular con letras      | `300abc`                       | Debe rechazar letras                        | Se mostró un mensaje indicando que el celular solo debe contener números.                       | Sí     | Captura 5  |
| P06 | Celular corto           | `300123`                       | Debe pedir 10 dígitos                       | El sistema informó que el celular debe tener exactamente 10 dígitos.                            | Sí     | Captura 6  |
| P07 | Correo inválido         | `correo.com`                   | Debe pedir formato válido                   | Se mostró un mensaje solicitando un correo electrónico válido.                                  | Sí     | Captura 7  |
| P08 | Municipio corto         | `A`                            | Debe pedir mínimo 3 caracteres              | El formulario indicó que el municipio debe tener al menos 3 caracteres.                         | Sí     | Captura 8  |
| P09 | Registro correcto       | Datos completos válidos        | Debe guardar en tabla                       | El registro fue almacenado correctamente y apareció en la tabla de registros.                   | Sí     | Captura 9  |
| P10 | Registro duplicado      | Mismo documento/correo/celular | Debe rechazar duplicado                     | El sistema detectó el registro duplicado y mostró un mensaje de advertencia.                    | Sí     | Captura 10 |
| P11 | Exportar JSON           | Clic en exportar JSON          | Debe descargar archivo JSON                 | El archivo JSON se descargó correctamente con la información registrada.                        | Sí     | Captura 11 |
| P12 | Exportar CSV            | Clic en exportar CSV           | Debe descargar archivo CSV                  | El archivo CSV se generó y descargó correctamente.                                              | Sí     | Captura 12 |

## Conclusión de pruebas

Durante las pruebas se verificaron tanto casos válidos como inválidos para comprobar el funcionamiento del formulario. Inicialmente se detectaron errores al ingresar datos incorrectos, pero el sistema mostró mensajes claros que permitieron corregir la información. Después de realizar las pruebas y revisar las validaciones, todas las funciones principales operaron correctamente, incluyendo el registro de datos, la detección de duplicados y la exportación en formatos JSON y CSV. Esta actividad permitió comprender la importancia de validar la información antes de almacenarla para mantener la integridad de los datos y ofrecer una mejor experiencia de usuario.
