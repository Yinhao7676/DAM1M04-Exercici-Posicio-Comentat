# DAM1M04-Exercici-Posicio-Comentat — copia explicada para estudiar

Copia de [DAM1M04-Exercici-Posicio](https://github.com/Yinhao7676/DAM1M04-Exercici-Posicio), tomada del commit `3e343ef21f1d9f5a1cedcb543be7cdf1b0902f75` de su rama principal.

Los originales no se han modificado. Se conserva su historial de main y se añade un commit con explicaciones. Esta copia mantiene su misma visibilidad en GitHub.

## Empieza por aquí

1. Abre [index.html](index.html) en la vista de código de GitHub o en Visual Studio Code.
2. Lee el comentario **Línea original N** y la línea de código que aparece justo debajo. En el DOCTYPE, la explicación está justo después para dejar la declaración al principio.
3. No necesitas memorizar los nombres de las clases: son etiquetas inventadas para conectar HTML y CSS.
4. Para ver la página, abre ese archivo en un navegador o con Live Server. Los comentarios se leen en el código y no aparecen en la página.
5. Si practicas cambiando un valor, cambia solo uno, guarda y observa el resultado.

Se explica cada línea original no vacía de los archivos HTML y CSS, incluidos los estilos dentro de `<style>`. Las líneas vacías solo separan bloques. Las imágenes se conservan sin cambios.

## Archivos comentados

- [contacte.html](contacte.html) — 89 líneas originales explicadas.
- [global.css](global.css) — 53 líneas originales explicadas.
- [index.html](index.html) — 88 líneas originales explicadas.
- [productes.html](productes.html) — 77 líneas originales explicadas.

## Cómo leer el código desde cero

| Código | Qué significa |
| --- | --- |
| `<p>Hola</p>` | Abre un párrafo, escribe Hola y lo cierra. La barra / indica el cierre. |
| `class="carta"` | Da al elemento una clase reutilizable. Se selecciona con `.carta` en CSS. |
| `id="nom"` | Identificador único. En CSS se selecciona con `#nom` y un enlace puede apuntar a `#nom`. |
| `selector { propiedad: valor; }` | En CSS el selector dice a quién afecta, la propiedad qué cambia y el valor cómo queda. |
| `color` / `background-color` | Color del texto / color del fondo. |
| `margin` / `padding` | Espacio exterior / espacio interior entre contenido y borde. |
| `border` / `border-radius` | Borde de la caja / redondeado de esquinas. |
| `font-family` / `font-size` | Tipo de letra / tamaño de letra. |
| `px` / `%` | Píxeles CSS / porcentaje respecto a una referencia (por ejemplo, el ancho del contenedor). |
| `#245c3b` | Un color escrito en hexadecimal. No es un id si aparece como valor de una propiedad. |
| `a:hover` | Regla para un enlace mientras el ratón está encima. |
| `<!-- explicación -->` | Comentario HTML: el navegador no lo muestra. |
| `/* explicación */` | Comentario CSS: el navegador no lo ejecuta. |


## Qué debes entender en este ejercicio

- **Menú fijo:** `position: fixed` y `top: 0` mantienen el menú arriba al hacer scroll. Sale del flujo normal: por eso `main` tiene un margen superior de 90px para no quedar tapado.
- **Contenido centrado:** `max-width: 1100px` limita la anchura. En `margin: 90px auto 30px`, 90px es arriba, auto es izquierda/derecha y 30px es abajo. Los laterales automáticos centran la caja cuando sobra espacio.
- **Flexbox:** el contenedor lleva `display: flex`. `gap` separa las tarjetas. `flex-wrap: wrap` permite que pasen a otra fila si no caben.
- **Tarjetas:** `flex: 1 1 260px` significa que pueden crecer, pueden encogerse y parten de una base de 260px; no es un mínimo absoluto.
- **Grid:** Contacte utiliza `display: grid` y `grid-template-columns: 1fr 1fr`: dos columnas iguales. Bajo 700px se cambia a `1fr`: una sola columna.
- **Fotos:** `src` contiene la dirección de la imagen; `alt` describe su contenido. Estas fotos se descargan de Internet: pueden fallar aunque el HTML sea correcto. `object-fit: contain` permite ver la imagen entera sin deformarla.
- **Formulario:** `label for="nom"` se relaciona con `input id="nom"`. `required` exige rellenar el campo al enviar y `type="email"` comprueba un formato básico. No existe un servicio de envío de mensajes en este proyecto.
- **Categorías:** `href="#samarreta"` desplaza hasta `id="samarreta"`. Estos enlaces no son filtros que oculten las otras tarjetas.
- **Botón:** el botón submit de la portada pertenece a un formulario con `action="productes.html"`; lleva a esa página.

## Orden recomendado de lectura

1. `global.css`: estilos comunes, menú, contenedor, botón y pie.
2. `index.html`: presentación, tres tarjetas y banda de beneficios con Flexbox.
3. `productes.html`: tarjetas adaptables e imágenes.
4. `contacte.html`: Grid, campos y adaptación a una columna.

## Preguntas para practicar

1. ¿En qué se diferencian HTML y CSS? HTML organiza el contenido; CSS define su apariencia y distribución.
2. ¿En qué se diferencian clase e id? La clase se puede repetir; el id debe ser único en la página.
3. ¿Qué cambia al aumentar padding? Crece el espacio interior. Al aumentar margin cambia el exterior.
4. ¿Qué hace href? Indica el destino de un enlace. ¿Y src? Indica el recurso que se carga, por ejemplo una imagen.
5. ¿Por qué un estilo no se aplica? Revisa el nombre del archivo CSS, el selector, las mayúsculas y si otra regla tiene más prioridad.

Las explicaciones son material de estudio añadido con asistencia de IA. No cambian el código original ni garantizan que el original esté libre de errores. Practica con pequeños cambios para poder explicarlos con tus propias palabras.
