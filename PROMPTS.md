# Bitácora de IA

## Registro de las consultas

### 1. Última tarjeta de Jacob Joustar

Como primer pront le pedi a la i.a que completara lo que va en la ultima tarjeta de jacob joustar

pront : auto completa esto (img)

respuesta : Jacob Joustar  
Chief Manager  
“Embrace really nails it! Creative ideas meet an approachable style. They’re where artistry meets strategy. I’m thrilled with what we achieved!”

Completé las partes cortadas como una propuesta; no se alcanza a leer la cita original entera.

### 2. Difuminación

Luego en el momento de la cuarta regla del css cuando estaba haciendo la parte principal me tope con un problema y este era que no sabia como hacer la difuminacion le mande este pront a la i.a

necesito hacer una difuminacion este es el css que tengo le mande el css y le mande una imagen de el ejemplo que nos dieron a replicar

Respuesta: #ffb34733). Para que el brillo sea verde lima y se desvanezca hacia abajo, reemplaza solo el background dentro de .hero:

- Primera línea: el brillo empieza arriba, en el centro. #d6f98a33 es tu verde lima con un 20 % de opacidad; hacia el 70% se vuelve transparente y deja ver el fondo oscuro del body.
- Segunda línea: dibuja las rayas diagonales. Si quieres solo el brillo, elimina esa línea y termina la primera con ; en vez de ,.

la solucion que me dio no fue la correcta entonces se lo pedi otra ves espeficicando que queria
pero no me daba el resultado que queria asi que mejor lo deje asi por ahora y dejare ese paso al utimo

### 3. Grid, Flexbox y la imagen

despues de que termine de definir mi css le pedi que me diera el difuminado bien y lo logro luego queria empezar con el grid y el flexbox para divir las tarjetas y que la pagina se vea como lo solicitado pero tenia un problema que me estaba empezando a estresar y es que la imagen del baner no se divida no sabia si era por que no estaba aplicando el grid a la clase correcta o que asi que le pregunte a la i.a

respuesta: Tu CSS decía `.about { display: grid; }`, pero ninguna sección tenía la clase `about` en minúsculas. La imagen ya estaba bien ubicada: sin Grid, el navegador simplemente la ponía debajo del texto. Al corregir la clase, Grid toma los dos hijos de la sección (el `<div>` del texto y la `<img>`) y los pone lado a lado desde 768px. En celular siguen apilados a propósito.

### 4. Fotos de las personas

despues pregunte como ponerle foto a las personas

respuesta: En index.html, busca el testimonio de Amelia Joseph. Dentro de su `<figcaption>`, reemplaza el `<span class="avatar" aria-hidden="true"></span>` por esta imagen:

```html
<img class="avatar" src="assets/img/avatares/amelia-joseph.jpg"
     alt="" width="44" height="44">
```

Guarda la foto en assets/img/avatares/ y ajusta el nombre y la extensión del src al archivo real. Deja el nombre de Amelia al lado, donde ya está. Por eso la foto puede llevar alt="".

En Css/styles.css, debajo de .avatar, agrega:

```css
img.avatar {
  object-fit: cover;
}
```

Tu clase .avatar ya la hace redonda. object-fit: cover llena el círculo sin estirar la cara. Cuando se vea la primera, haz lo mismo con Jacob Joshua y Jacob Joustar, cambiando solo el src.

## Resumen de la bitácora

Usé ChatGPT para revisar el código, recibir versiones corregidas de HTML y CSS y resolver dudas de diseño. Estos son algunos de los prompts que usé:

| Objetivo | Prompt exacto | Técnica | Qué respondió y qué hice |
| --- | --- | --- | --- |
| Completar el texto cortado de Jacob | «auto completa esto su nombre es jacob joustar» | Imagen de referencia + dato concreto | Me dio una frase de ejemplo. La usé como texto de muestra, no como una cita original verificada. |
| Ubicar el brillo fuera del banner | «se sigo viendo mal mira el ejemplo que te mande necesito eso» | Comparación con una referencia visual | Identificó dos brillos laterales. Puse esos degradados en `main` y dejé el de la portada en `.hero`. |
| Poner la imagen al lado del texto | «este es mi index dime por que no esta como necesito y mandamelo corregido» | Código adjunto + diagnóstico | Detectó que `About Us` no coincidía con `.about`. Corregí la clase y mantuve la imagen como hija directa de la sección. |
| Repetir el formulario en el boletín | «se ve perfecto pero ahora quiero que se vea asi abajo tanbien» | Ejemplo que ya funcionaba + reutilización | Reutilicé `.form-inline` con un `id` distinto. Después quité una regla de escritorio que movía el formulario de abajo a otra fila. |
| Poner las fotos de los testimonios | «listo y ahora para ponerle la foto a las personas» | Una tarea concreta sobre el código existente | Reemplacé los círculos vacíos por imágenes y usé `object-fit: cover`. Adapté las rutas a mis archivos de `assets/icons/`. |

## Reflexión

Al principio la IA colocó el brillo en el banner o al pie de la página. Vi que no coincidía al comparar mi resultado con el diseño. Le pedí que mirara el ejemplo y ajusté dónde iban los degradados.