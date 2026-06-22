# PetCare Manager

CRUD de mascotas y especies con Vue 3, pensado como entrega rápida para la materia (ver nota importante más abajo).

## Estructura

```
petcare-vscode/
├── index.html        ← punto de entrada
├── css/
│   └── style.css      ← todos los estilos (tema oscuro azul)
└── js/
    └── app.js          ← lógica Vue 3 (datos, CRUD, validaciones)
```

## Cómo abrirlo en VS Code

1. Abrí la carpeta `petcare-vscode` en VS Code (`File → Open Folder...`).
2. Instalá la extensión **Live Server** (de Ritwick Dey) si no la tenés — buscala en la pestaña Extensions.
3. Clic derecho sobre `index.html` → **"Open with Live Server"**.
4. Se abre el navegador en `http://127.0.0.1:5500` (o similar) con la app funcionando.

> No hace falta Node, npm ni instalar nada más. Vue se carga desde un CDN, por eso necesitás conexión a internet la primera vez (para traer la librería de Vue y las tipografías de Google Fonts). Si no tenés Live Server, también podés simplemente hacer doble clic en `index.html` y abrirlo directo en el navegador.

## Qué hace cada parte

- **`js/app.js`**: contiene los datos simulados de `especies` y `mascotas` (en memoria, no hay base de datos real), las validaciones, el CRUD completo, los filtros/orden de la tabla y los toasts.
- **`css/style.css`**: la identidad visual oscuro/azul (paleta, tipografías, animaciones).
- **`index.html`**: solo carga las fuentes, Vue desde CDN, y enlaza los dos archivos anteriores.

## ⚠️ Importante para tu defensa

La consigna original pide **Laravel + Vue** con base de datos real (MySQL) en 3FN, modelos Eloquent con relaciones `belongsTo`/`hasMany`, y validación en el backend (Form Requests). Esta versión es **standalone en HTML/CSS/JS**: simula esa arquitectura (misma lógica, misma normalización conceptual, mismas validaciones) pero todo corre en el navegador, sin servidor ni base de datos real. Es una solución de emergencia para entregar a tiempo — contale esto a tu profesor si te preguntan por el backend.
