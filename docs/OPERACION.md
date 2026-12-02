# Cómo operar el sitio mientras no existe el panel

Mientras el panel de administración no esté publicado, las prendas se cargan a mano en la consola de Firebase. Son cinco minutos por prenda la primera vez.

## 1. Comprimir la foto antes de subirla

Esto es lo que mantiene el sitio gratis y rápido. Objetivo: **1200 px de ancho y menos de 300 KB**.

- **En el celular:** app gratuita Squoosh o la opción "Comprimir" de la galería.
- **En computadora:** squoosh.app → arrastrar la foto → formato WebP, calidad 80 → descargar.

Si la foto pesa 3 MB y se sube así, el sitio consume diez veces más transferencia y en un mes con movimiento se acaba el plan gratuito.

## 2. Subir la foto a Storage

1. Consola de Firebase → **Storage** → carpeta `prendas`.
2. Crear una carpeta con el nombre de la prenda, por ejemplo `vestido-aurora`.
3. Subir el archivo `.webp`.
4. Clic en el archivo → **Copiar URL de descarga**. Esa URL es la que se pega en el campo `fotoUrl`.

## 3. Crear el documento de la prenda

Firestore → colección `prendas` → **Agregar documento**:

| Campo | Tipo | Ejemplo |
|---|---|---|
| `nombre` | string | Vestido Aurora |
| `categoria` | string | Vestidos |
| `precio` | number | 32500 |
| `color` | string | #8e2a5b |
| `ocasiones` | array | noche, evento |
| `estilos` | array | romantico, moderno |
| `stock` | map | XS: 2, S: 4, M: 5, L: 3, XL: 0 |
| `fotoUrl` | string | https://firebasestorage... |
| `activo` | boolean | true |
| `orden` | number | 1 |

`color` es solo el fondo de la tarjeta cuando la prenda no tiene foto; sirve para que el catálogo se vea ordenado.

`orden` define la posición en el catálogo: 1 primero, 999 al final.

## 4. Operaciones del día a día

| Quiero… | Qué hago |
|---|---|
| Ocultar una prenda | poner `activo` en `false`. No se borra nada. |
| Cambiar el precio | editar el campo `precio` y guardar. |
| Marcar agotada una talla | poner el stock de esa talla en `0`. |
| Reordenar el catálogo | cambiar el número de `orden`. |
| Leer los comentarios | Firestore → colección `comentarios`, ordenar por `fecha`. |
| Cambiar el WhatsApp | Firestore → `config` → `site` → campo `whatsapp`, solo dígitos con código de país. |

Los cambios se ven en el sitio al recargar la página. No hay que publicar nada de nuevo.

## 5. Qué no tocar

- **Reglas** de Firestore y Storage: si se borran, cualquiera puede editar el catálogo.
- **Colección `auditoria`**: es el registro de cambios.
- **Usuarios** de Authentication: cada usuario nuevo puede escribir en la base de datos.

## 6. Si algo falla

| Síntoma | Causa probable | Solución |
|---|---|---|
| El sitio muestra el aviso amarillo | Firebase no respondió o `projectId` está vacío | revisar `FIREBASE_CONFIG` en `index.html` |
| No aparece una prenda | `activo` en `false`, o sin stock en la talla filtrada | revisar ambos campos |
| La foto no carga | URL copiada incompleta, o el archivo se borró de Storage | volver a copiar la URL de descarga |
| El botón de WhatsApp no abre | número con `+`, espacios o guiones | dejar solo dígitos, con código de país |
