# deldarien.com — primer borrador

Página estática. No necesita build ni servidor: `index.html` + carpeta `images/`.

## Estructura

```
index.html
images/
  hero.jpg
  tagua.jpg
  canasta.jpg
  cacao.jpg
  productor.jpg
  viaje-piragua.jpg
  viaje-aves.jpg
  viaje-golfo.jpg
```

Si una imagen falta, el bloque se muestra con su textura de fondo y el nombre del archivo
que hace falta. La página no se rompe.

## Publicar en GitHub Pages

1. Crear un repositorio nuevo en GitHub, por ejemplo `deldarien`. Público.
2. Subir el contenido de esta carpeta a la raíz del repositorio (`index.html` y `images/`).
   Se puede arrastrar los archivos en "Add file → Upload files".
3. En el repositorio: **Settings → Pages**.
4. En "Source" elegir **Deploy from a branch**; en "Branch" elegir `main` y carpeta `/ (root)`. Guardar.
5. En un minuto la página queda en `https://<usuario>.github.io/deldarien/`. Ese es el link para compartir.

Para usar el dominio propio más adelante: en **Settings → Pages → Custom domain** escribir
`deldarien.com`, y en el proveedor del dominio apuntar los registros DNS a GitHub Pages
(un registro `CNAME` de `www` a `<usuario>.github.io`, o los cuatro registros `A` del dominio raíz).

## Imágenes

Los archivos deben llamarse exactamente como la lista de arriba, en formato `.jpg`,
horizontales, alrededor de 1600 px de ancho (el hero, 2400 px).

### Dónde poner los prompts

En cualquier generador de imágenes: ChatGPT, Gemini, Copilot o Midjourney. Se pega un
prompt por vez, se descarga el resultado, se le pone el nombre de archivo indicado y se
guarda en `images/`. Agregar al final de cada prompt: *photorealistic, no text, no watermark*.

| Archivo | Prompt |
|---|---|
| `hero.jpg` | Wide documentary photograph, dense tropical rainforest river in Darién, Panama, muted green light, morning mist, a wooden dugout canoe far in frame, natural color, 35mm, horizontal |
| `tagua.jpg` | Product photograph of a small carved tagua nut figurine of a tree frog, ivory-colored vegetable ivory, hand-carved, on a dark neutral surface, soft side light, macro |
| `canasta.jpg` | Product photograph of a finely woven palm-fiber basket with geometric black and natural pattern, Central American Indigenous weaving, dark background, soft light |
| `cacao.jpg` | Product photograph of raw fermented cacao beans in a burlap sack, warm brown tones, dark background, top-down |
| `productor.jpg` | Documentary portrait of an artisan working with hand tools in a wooden open-air workshop in the tropics, natural light, respectful and calm, not posed |
| `viaje-piragua.jpg` | Documentary photo, dugout canoe on a wide brown jungle river, forest wall behind, overcast light |
| `viaje-aves.jpg` | Documentary photo of dense rainforest canopy at dawn, layered greens, birdwatching mood, no people |
| `viaje-golfo.jpg` | Documentary photo of mangrove channel and small artisanal fishing boat, Pacific coast of Panama, low tide, muted color |

Las imágenes generadas son para el borrador. Antes de publicar la versión definitiva
conviene reemplazarlas por fotos reales: la página promete certificado de origen, y una
imagen artificial trabaja en contra de esa promesa.

## Contenido pendiente de confirmar

- Nombres reales de productores, comunidades y precios (hoy son ejemplos).
- Dirección y contacto del acopio.
- Versión en inglés.
