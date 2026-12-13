# Recipes

[English](README.md) | Español

La colección de recetas, una mezcla heterogénea de elementos o ingredientes. Cada
receta es Markdown simple pensado para leerse en GitHub: sin paso de compilación
ni aplicación.

## Recetas

| Receta | Qué es |
| --- | --- |
| [Aileen's Hummus](recipes/aileen-hummus/recipe-spanish.md) | Hummus cremoso con tahini, limón, ajo y pimentón. |
| [Alicia's Banana Bread](recipes/alicia-banana-bread/recipe.md) | Pan de plátano con canela y nuez moscada. |
| [Butternut Squash Stuffed Shells](recipes/butternut-squash-stuffed-shells/recipe-spanish.md) | Conchas jumbo con calabaza asada, ricotta y salsa de parmesano. |
| [Carne Asada](recipes/carne-asada/recipe-spanish.md) | Carne a la parrilla con arroz de cilantro, pico de piña y guacamole. |
| [Friyay Pizza](recipes/friyay-pizza/recipe-spanish.md) | Masa mezclada a mano para una pizza de 12 pulgadas. |
| [Taco Casserole](recipes/taco-casserole/recipe-spanish.md) | Pollo, pimientos y frijoles negros con totopos y queso. |
| [Tater Brick Bites](recipes/tater-brick-bites/recipe-spanish.md) | Papas crujientes con mantequilla cajún y salsa dulce y ácida. |

## Estructura

```text
recipes/
  recipe-name/
    recipe.md            # idioma original
    recipe-english.md    # traducción opcional (o recipe-spanish.md)
    images/              # fotos opcionales
templates/
  recipe.md              # empieza aquí en inglés
  recipe-spanish.md      # empieza aquí en español
```

## Agregar una receta

1. Crea `recipes/recipe-name/`, el slug en kebab-case del título de la receta, y
   copia la plantilla de su idioma (`templates/recipe.md` o
   `templates/recipe-spanish.md`) dentro como `recipe.md`.
2. Completa las secciones y elimina las que no necesites.
3. Pon las fotos en `recipes/recipe-name/images/` y referéncialas de forma
   relativa, por ejemplo `![Recipe Name](images/hero.jpg)`.

## Formato de las recetas

`templates/recipe.md` es la forma canónica, con
`templates/recipe-spanish.md` como su contraparte en español. Estas reglas
mantienen la colección consistente y legible:

- **Nombres de carpeta** son el slug en kebab-case minúsculas del `# Title` de
  la receta (`butternut-squash-stuffed-shells`, `aileen-hummus`), mientras que el
  título usa Title Case (`Butternut Squash Stuffed Shells`). Escribe
  `Aileen's Hummus` en el título y `aileen-hummus` en la ruta. Acredita un nombre
  personal con un campo `From` opcional.
- **Traducciones** conservan el original como `recipe.md` y agregan
  `recipe-english.md` o `recipe-spanish.md` junto a él, replicando el mismo
  título, metadatos y estructura. Los nombres de carpeta y los `# Titles` nunca
  se traducen; solo el cuerpo cambia de idioma, así que un archivo en español
  tiene `## Ingredientes`, `## Instrucciones` y
  `| Ingrediente | Cantidad | Preparación |`.
- **Metadatos** son una lista de viñetas justo debajo del título con `Tiempo`,
  `Rinde` y `Fuente`, y los opcionales `De` y `Etiquetas`. Omite un campo en
  lugar de adivinarlo.
- **Ingredientes** son una tabla GFM con las columnas `Ingrediente`, `Cantidad` y
  `Preparación`. Deja `Preparación` vacía cuando no haya nada que decir, y escapa
  una barra vertical literal como `\|`. La tabla es la lista de compras; no hay
  una sección de compras aparte.
- **Ingredientes básicos de la casa** — sal, pimienta, aceite, mantequilla,
  harina, azúcar — se omiten de la tabla a menos que la cantidad importe. Dilo en
  una línea bajo el encabezado.
- **Comidas de varios componentes** agrupan ingredientes e instrucciones bajo
  encabezados `###` de componente. Las recetas simples quedan planas.
- **Instrucciones** son una lista ordenada. Escribe cada elemento como `1.` para
  que las ediciones nunca requieran renumerar, e indica cómo saber que un paso
  está listo — color, textura, tiempo o temperatura.
- **Cantidades por paso** son viñetas opcionales, usadas solo cuando un
  ingrediente se divide o se agrega por etapas (`- 2 cucharaditas de aceite de
  oliva`). La tabla de `Ingredientes` es la lista de compras autoritativa.
- **`Para Servir`** contiene coberturas y guarniciones opcionales. **`Notas`**
  contiene conservación, sustituciones y qué cambiar la próxima vez.

Orden de las secciones: descripción, metadatos, `Ingredientes`, `Instrucciones`,
y luego las secciones opcionales como `Para Servir`, `Cronograma de preparación`
y `Notas`.
