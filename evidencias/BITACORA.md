# Bitácora de aprendizaje

## Datos generales

* Nombre: Juan David Rodríguez García
* Fecha: 26/06/2026
* Actividad: Semana 13 - Taller práctico: validación de formularios, integridad de datos y experiencia de usuario UX
* Integrantes, si aplica: Trabajo individual

---

## 1. Exploración inicial

**¿Qué entendiste del propósito del proyecto?**

**Respuesta:**

Entendí que el proyecto busca enseñar cómo validar correctamente la información que ingresa un usuario en un formulario web, mejorar la experiencia de uso y garantizar que los datos almacenados sean completos, correctos y confiables mediante diferentes pruebas y modificaciones.

---

## 2. Archivos revisados

| Archivo            | Lo revisé | Qué entendí                                                                            |
| ------------------ | --------- | -------------------------------------------------------------------------------------- |
| `index.html`       | Sí        | Contiene la estructura del formulario y de la página.                                  |
| `css/styles.css`   | Sí        | Controla el diseño, colores y apariencia visual del sitio.                             |
| `js/data.js`       | Sí        | Almacena datos utilizados por la aplicación, como listas y mensajes.                   |
| `js/validators.js` | Sí        | Contiene las reglas para validar la información ingresada por el usuario.              |
| `js/storage.js`    | Sí        | Guarda y recupera información mediante localStorage.                                   |
| `js/ui.js`         | Sí        | Muestra mensajes, tablas, estadísticas y actualiza la interfaz.                        |
| `js/app.js`        | Sí        | Coordina el funcionamiento general del proyecto y responde a las acciones del usuario. |

---

## 3. Cambios realizados

| Cambio                                             | Archivo            | Por qué lo hice                                  | Cómo lo probé                                            |
| -------------------------------------------------- | ------------------ | ------------------------------------------------ | -------------------------------------------------------- |
| Aumenté el mínimo de caracteres del nombre a 3.    | `js/validators.js` | Para evitar nombres demasiado cortos.            | Probé nombres de dos y tres caracteres.                  |
| Mejoré el mensaje de error del correo electrónico. | `js/validators.js` | Para hacerlo más claro para el usuario.          | Ingresé un correo inválido y verifiqué el nuevo mensaje. |
| Cambié el color de los campos con error.           | `css/styles.css`   | Para identificar fácilmente los datos inválidos. | Probé varios errores y comprobé el cambio visual.        |

---

## 4. Errores encontrados

| Error                                      | Posible causa                                 | Solución aplicada                                     |
| ------------------------------------------ | --------------------------------------------- | ----------------------------------------------------- |
| El formulario aceptaba nombres muy cortos. | La validación era poco estricta.              | Se aumentó el número mínimo de caracteres permitidos. |
| El mensaje del correo era poco claro.      | El texto no explicaba cómo corregir el error. | Se reemplazó por un mensaje más descriptivo.          |

---

## 5. Reflexión final

**¿Qué aprendiste sobre validación de formularios?**

**Respuesta:**

Aprendí que validar un formulario ayuda a evitar que se almacenen datos incorrectos y mejora la calidad de la información desde el momento en que el usuario la ingresa.

**¿Qué aprendiste sobre integridad de datos?**

**Respuesta:**

Comprendí que mantener la integridad de los datos significa asegurar que la información sea correcta, completa y coherente para evitar errores durante el procesamiento.

**¿Qué aprendiste sobre experiencia de usuario UX?**

**Respuesta:**

Aprendí que una buena experiencia de usuario se logra mediante formularios claros, mensajes de error fáciles de entender y una interfaz que ayude al usuario a completar correctamente cada campo.
