# Bitácora de uso de IA | Valhalla

Usé ChatGPT para revisar y corregir partes de mi HTML y CSS, ajustar el diseño y completar un texto de muestra. Estos son cinco ejemplos de lo que pregunté y de lo que terminé usando.

## 1. Texto del testimonio de Jacob Joustar

- **Objetivo:** Completar la parte de la tarjeta que se veía cortada en la imagen.
- **Prompt:** «auto completa esto su nombre es jacob joustar».
- **Técnica:** Adjunté una imagen de referencia y di el nombre correcto.
- **Respuesta y decisión:** La IA propuso un texto en inglés para la tarjeta. Lo usé como texto de muestra porque la captura no permitía leer la cita original completa.

## 2. Difuminado del fondo

- **Objetivo:** Ubicar el brillo verde en las zonas que mostraba el diseño.
- **Prompt:** «se sigo viendo mal mira el ejemplo que te mande necesito eso».
- **Técnica:** Compartí mi CSS y pedí comparar el resultado con la referencia.
- **Respuesta y decisión:** Los primeros intentos ponían el brillo en la portada o al final de la página. Al revisar el ejemplo, identifiqué que iba a los lados. Dejé el brillo de arriba en `.hero` y puse los dos brillos laterales en `main`.

## 3. Imagen al lado del texto

- **Objetivo:** Hacer que Grid acomodara el texto y la imagen en dos columnas.
- **Prompt:** «este es mi index dime por que no esta como necesito y mandamelo corregido».
- **Técnica:** Adjunté el HTML y pedí que diagnosticara el problema.
- **Respuesta y decisión:** En el HTML tenía `class="About Us"`, pero el CSS buscaba `.about`. Cambié la clase a `about` y dejé la imagen fuera del `div` del texto. Así quedan lado a lado en pantallas anchas y apiladas en celular.

## 4. Formulario del boletín

- **Objetivo:** Que el campo y el botón quedaran juntos abajo, igual que en la portada.
- **Prompt:** «se ve perfecto pero ahora quiero que se vea asi abajo tanbien».
- **Técnica:** Mostré el resultado que ya funcionaba y pedí reutilizarlo.
- **Respuesta y decisión:** Usé `.form-inline` en los dos formularios, con un `id` distinto para cada campo. Quité una regla de escritorio que mandaba el campo y el botón del boletín a otra fila.

## 5. Fotos de los testimonios

- **Objetivo:** Poner las fotos dentro de los círculos sin que se estiraran.
- **Prompt:** «listo y ahora para ponerle la foto a las personas».
- **Técnica:** Pedí un cambio puntual sobre las tarjetas que ya tenía.
- **Respuesta y decisión:** Cambié los círculos vacíos por imágenes y usé `object-fit: cover`. La ruta sugerida era de ejemplo, así que la adapté a mi carpeta real, `assets/icons/`.

Tambien utilize la i.a para darle orden y a mis registros 


