# A la moda en CR con Seidy

Sitio web de la tienda: catálogo de prendas con filtros por talla, ocasión y presupuesto,
test de perfil de compra y contacto directo por WhatsApp.

- **Stack:** un solo `index.html` (HTML + CSS + JS) · Firebase (Firestore + Storage) · Vercel
- **Guía de publicación:** `GUIA_PUBLICACION.md`
- **Cómo cargar prendas:** `docs/OPERACION.md`
- **Seguridad y reglas:** `docs/SEGURIDAD.md`
- **Manual técnico completo (7 fases):** `docs/MANUAL.md`

## Estructura

```
index.html            sitio público (todo en un archivo)
panel/index.html      panel de administración (prendas, fotos, comentarios, textos)
GUIA_PUBLICACION.md   pasos para GitHub, Vercel y Firebase
firebase.json         configuración de despliegue de reglas
firestore.rules       reglas de la base de datos
storage.rules         reglas de las fotos
docs/                 manual, operación y seguridad
```

## Configuración

La conexión con Firebase se define en el bloque `FIREBASE_CONFIG` dentro de `index.html`.
Mientras `projectId` esté vacío, el sitio muestra el catálogo de ejemplo con un aviso amarillo.

Datos que consume:

- `prendas/{id}` — nombre, categoria, precio, color, ocasiones[], estilos[], stock, fotoUrl, activo, orden
- `config/site` — marca, whatsapp, hero
- `comentarios/{id}` — nombre, calificacion, texto, fecha, leido

## Desarrollo local

```bash
python3 -m http.server 8000
```
