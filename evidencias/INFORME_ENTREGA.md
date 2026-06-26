### **1. Descripción del proyecto**

**Respuesta:**

El proyecto consiste en una aplicación web para el registro de personas en talleres comunitarios. Permite ingresar información mediante un formulario, validar los datos antes de almacenarlos y mostrar los registros guardados. Además, incorpora herramientas como búsqueda, estadísticas, exportación de datos y mensajes de error que mejoran la experiencia del usuario y ayudan a mantener la integridad de la información.

---

### **2. Cambios realizados**

| Cambio                                               | Archivo modificado | Explicación técnica                                                                                         |
| ---------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------- |
| Se aumentó la edad mínima permitida de 13 a 14 años. | `js/validators.js` | Se modificó la regla de validación para aceptar únicamente usuarios desde los 14 años.                      |
| Se mejoró el mensaje de error del celular.           | `js/validators.js` | Se reemplazó el mensaje por uno más claro indicando que deben ingresarse 10 números sin letras ni espacios. |
| Se cambió el color de los campos con errores.        | `css/styles.css`   | Se modificaron los estilos para resaltar visualmente los campos inválidos y facilitar su identificación.    |

---

### **3. Validaciones revisadas o mejoradas**

**Respuesta:**

Se revisaron las validaciones del nombre, edad, correo electrónico, celular y selección del taller. También se comprobó que el formulario no permitiera registros con datos incompletos o incorrectos y que mostrara mensajes de ayuda para corregir cada error antes de enviar la información.

---

### **4. Mejoras de UX**

**Respuesta:**

Se mejoraron los mensajes de error para hacerlos más claros y fáciles de entender. Además, se modificó el estilo de los campos con errores para que fueran más visibles y se facilitó la identificación de la información que debía corregirse antes de enviar el formulario.

---

### **5. Pruebas realizadas**

**Respuesta:**

Se realizaron pruebas enviando el formulario vacío, ingresando una edad menor a la permitida, escribiendo un celular con letras, utilizando un correo sin formato válido y dejando campos obligatorios sin completar. Finalmente, se ingresó un registro con todos los datos correctos para verificar que el formulario funcionara correctamente y almacenara la información.


### **7. Reflexión final**

**Respuesta:**

Para convertir este proyecto en una aplicación profesional incorporaría un backend y una base de datos para almacenar la información de forma segura y permanente. También implementaría validaciones del lado del servidor para evitar datos inválidos o manipulados, autenticación de usuarios, control de permisos y cifrado de información sensible. Además, desarrollaría una API para facilitar la comunicación entre el frontend y el backend, mejoraría la interfaz para dispositivos móviles y realizaría pruebas automáticas para garantizar el correcto funcionamiento del sistema a medida que creciera el proyecto.
