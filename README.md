# Sitio de películas NG

Página web que muestra las películas más populares del momento, con su póster y título, usando la API pública de [The Movie Database (TMDB)](https://www.themoviedb.org/). Se navega por páginas con los botones **Anterior** y **Siguiente**.

## Qué hace

- Consulta el listado de películas populares de TMDB, en español (`es-MX`).
- Muestra los pósters en una cuadrícula de 4 columnas con el título debajo.
- Paginación con botones fijos en la parte inferior (página 1 a 1000).
- Maneja errores básicos de la API (llave inválida, recurso no encontrado y otros) y los registra en la consola.

## Tecnologías

- HTML5
- CSS3 (grid y tipografía Montserrat de Google Fonts)
- JavaScript puro (`fetch` y `async/await`), sin frameworks ni dependencias

## Estructura

```
sitio-peliculas-NG/
├── index.html    Estructura de la página
├── estilos.css   Cuadrícula, tarjetas y botones de paginación
└── app.js        Llamada a la API y paginación
```

## Cómo ejecutarlo

1. Crea una cuenta gratuita en TMDB y pide tu clave de API en tu perfil, sección *API*.
2. En `app.js`, pon tu clave en la variable que se usa en la URL de `fetch`.
3. Abre `sitio-peliculas-NG/index.html` en el navegador, o sírvelo con un servidor estático:

```bash
cd sitio-peliculas-NG
python -m http.server 8000
# luego abre http://localhost:8000
```

## Créditos

Datos e imágenes proporcionados por [TMDB](https://www.themoviedb.org/). Este producto usa la API de TMDB pero no está avalado ni certificado por TMDB.
