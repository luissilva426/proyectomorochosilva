# Geovisualizador Urbano de Machala — Sector Brisas del Mar

Visualizador interactivo del sector Brisas del Mar (Machala, Ecuador), construido con [Leaflet](https://leafletjs.com/) y datos geoespaciales embebidos en el propio HTML.

## Ver la página

Una vez publicada con GitHub Pages, la página estará disponible en:

```
https://<tu-usuario>.github.io/<nombre-del-repositorio>/
```

## Contenido

- `index.html` — página completa (HTML + CSS + JS + datos GeoJSON embebidos, sin dependencias externas propias).
- `LICENSE` — licencia del proyecto.

## Cómo funciona

El archivo `index.html` no depende de ningún otro archivo del repositorio: todo el CSS y JavaScript están incluidos dentro del mismo documento, y los datos del mapa están embebidos como JSON. Los únicos recursos externos son las librerías cargadas por CDN (Leaflet y Google Fonts).

## Publicar en GitHub Pages

1. Ve a **Settings → Pages** en este repositorio.
2. En "Build and deployment" selecciona **Deploy from a branch**.
3. Elige la rama `main` y la carpeta `/ (root)`.
4. Guarda los cambios y espera 1-2 minutos.
