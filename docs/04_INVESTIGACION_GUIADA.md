# Investigación guiada

## Preguntas técnicas

**1. ¿Qué diferencia hay entre validación del lado del cliente y validación del lado del servidor?**

La validación del lado del cliente se realiza en el navegador antes de enviar la información, mientras que la validación del lado del servidor se ejecuta cuando los datos llegan al servidor para comprobar que sean seguros y correctos.

**2. ¿Por qué no es suficiente validar solo con HTML?**

Porque las validaciones de HTML pueden ser modificadas o desactivadas por un usuario. Por eso también es necesario validar la información con JavaScript y nuevamente en el servidor.

**3. ¿Para qué sirve `localStorage`?**

Sirve para guardar información en el navegador del usuario de forma permanente, permitiendo conservar datos aunque la página se cierre o se recargue.

**4. ¿Qué riesgos tiene guardar información sensible en `localStorage`?**

La información puede ser vista o robada por personas con acceso al navegador o mediante ataques si la aplicación tiene vulnerabilidades. Por eso no es recomendable almacenar contraseñas o datos confidenciales.

**5. ¿Qué es una expresión regular?**

Es un patrón utilizado para comprobar si un texto cumple un formato determinado, por ejemplo un correo electrónico, un número telefónico o una contraseña.

**6. ¿Qué significa UX?**

UX significa Experiencia de Usuario. Se refiere a la facilidad, comodidad y satisfacción que tiene una persona al utilizar una aplicación o sitio web.

**7. ¿Qué es accesibilidad web?**

Es el conjunto de prácticas que permiten que todas las personas, incluyendo aquellas con alguna discapacidad, puedan utilizar una página web sin dificultades.

**8. ¿Por qué los mensajes de error deben ser claros?**

Porque ayudan al usuario a entender qué hizo mal y cómo corregirlo, evitando confusión y mejorando la experiencia de uso.

**9. ¿Qué es una prueba manual de software?**

Es una revisión realizada por una persona que utiliza el programa para comprobar que sus funciones trabajen correctamente y detectar posibles errores.

**10. ¿Qué significa depurar código?**

Significa identificar, analizar y corregir errores en un programa para mejorar su funcionamiento y obtener los resultados esperados.

---

# Mini investigación aplicada

**Formulario analizado:** Formulario de registro de una cuenta de Google.

**¿Qué campos solicita?**

Solicita nombre, apellido, nombre de usuario, contraseña, confirmación de contraseña, número de teléfono y correo de recuperación.

**¿Qué validaciones parece tener?**

Verifica que los campos obligatorios estén completos, que el correo tenga un formato válido, que el nombre de usuario no esté repetido y que la contraseña cumpla requisitos de seguridad.

**¿Qué mensajes de error muestra?**

Muestra mensajes específicos indicando qué campo tiene el problema y cómo corregirlo, por ejemplo cuando el correo ya existe o la contraseña es demasiado corta.

**¿Qué mejorarías en su UX?**

Agregaría ejemplos visibles en algunos campos y una explicación más sencilla para ciertos requisitos de la contraseña.

**¿Qué datos podrían quedar mal si no se validan?**

Podrían almacenarse correos inválidos, contraseñas débiles, números telefónicos incorrectos o usuarios duplicados, afectando la seguridad y la calidad de la información.
