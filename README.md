# PeliculasFlix

Plugin de Kino: películas en español latino, castellano o subtituladas de pelisflixhd.love (antes pelisflixhd.blog).

- **Pantalla propia** (se abre desde el botón **Plugins**): un slider con el carrusel del sitio, pestañas Inicio, Populares y Géneros, filas por género, "Continuar viendo" y un buscador con historial.
- **Header y ajustes:** el logo de PeliculasFlix en la barra, un engranaje con la página de ajustes (idioma preferido) y los logos de título de TMDB sobre cada slide, cuando Kino puede buscarlos.
- **Catálogo:** todo sale de la API GraphQL del sitio: listas por orden y por género con paginación, carrusel y búsqueda.
- **Servidores:** cada película trae varios servidores (ok.ru, Uqload, StreamWish y familia, Filemoon/Byse, VOE, Streamtape, Doodstream y Nupload). Los abre **Kino Resolver** (`xuper-plugin/kino-plugin-kino-resolver`), que este plugin necesita: mientras falte, la pantalla muestra el botón para instalarlo. El mejor que abre reproduce y los demás quedan como copias en el menú Servidor.
- **Navegador oculto:** lo que Kino Resolver no puede abrir se intenta en el navegador oculto de Kino (`"browser": true`; se aprueba al instalar).
- **Hosts:** se declaran los del sitio, su API, los reproductores y las carátulas de TMDB; el video puede salir de otros hosts (`streamHosts: any`, aviso en rojo al instalar).

## Límites

Muchos enlaces del catálogo están muertos (VOE, Filemoon y Streamtape devuelven 404): es el estado del sitio, no del plugin.

## Construir y probar

```bash
npm run build      # empaqueta src/plugin.js en plugin.js con esbuild
node sdk/validate.mjs .
node --test test/plugin.test.mjs
```
