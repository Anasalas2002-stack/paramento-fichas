# Fichas Paramento

Fichas públicas de los inmuebles de Paramento, en GitHub Pages y sin costo.

- Portada: `https://anasalas2002-stack.github.io/paramento-fichas/`
- Ficha de un inmueble: `https://anasalas2002-stack.github.io/paramento-fichas/ficha/?PR-21`

## De dónde salen los datos

La ficha lee la hoja "Inmuebles" de la Base de datos Paramento a través de una aplicación web de Apps Script (`Fichas.gs`).
Cuando el bot de Telegram guarda un inmueble, su ficha existe de inmediato: no hay que publicar nada.

1. Pega `Fichas.gs` en el proyecto de Apps Script del bot y ejecuta `compartirFotos()` una vez.
2. Implementar > Nueva implementación > Aplicación web (ejecutar como: yo; acceso: cualquier usuario).
3. Pega la URL `/exec` en `config.js`.

Mientras `config.js` esté vacío, las fichas salen de `inventario.json` (hoy solo PR-21, con sus fotos en `fotos/PR-21/`).
