
---

## 🧱 1. Estructura del formulario (`index.html`)

- Contiene etiquetas `<label>` correctamente asociadas a los campos.
- Incluye los tipos de entrada más comunes:
  - `text` → Nombre  
  - `email` → Correo electrónico  
  - `number` → Edad  
  - `password` → Contraseña  
- Se incluye un botón **Enviar** y un párrafo `<p>` para mostrar mensajes.

Ejemplo de estructura:
```html
<form id="registroForm">
  <label for="nombre">Nombre:</label>
  <input type="text" id="nombre" name="nombre" placeholder="Escribe tu nombre">
  ...
  <button type="submit">Enviar</button>
</form>
