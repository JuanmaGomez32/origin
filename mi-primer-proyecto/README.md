# ¿Qué es HTML?

**HTML** significa *HyperText Markup Language* (Lenguaje de Marcado de Hipertexto). Es el componente más básico de la web y define el significado y la estructura del contenido web.

## 1. Conceptos Clave
*   **No es un lenguaje de programación:** A diferencia de Python o JavaScript, HTML no tiene lógica condicional ni funciones; es un lenguaje de **marcado** que organiza el contenido.
*   **Hipertexto:** Se refiere a los enlaces (links) que conectan páginas web entre sí.
*   **Marcado:** Se refiere a las etiquetas (`tags`) que se usan para anotar texto, imágenes y otros contenidos para que el navegador sepa cómo mostrarlos.

## 2. Estructura de una Etiqueta
Casi todos los elementos en HTML tienen una etiqueta de apertura y una de cierre:

` <etiqueta> Contenido </etiqueta> `

Por ejemplo:
`<h1>Este es un título principal</h1>`

## 3. Anatomía de un Documento Básico
Todo archivo HTML debe tener esta estructura mínima:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Título de la pestaña</title>
</head>
<body>
    <h1>Hola Mundo</h1>
    <p>Este es un párrafo de ejemplo.</p>
</body>
</html>