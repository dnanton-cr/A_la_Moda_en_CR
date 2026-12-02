# Publicar el sitio · A la moda en CR con Seidy

Guía corta para dejar el sitio en línea. El detalle técnico completo está en `docs/MANUAL.md` (fases 1, 2 y 3).

---

## 0. Probar antes de publicar

```bash
cd carpeta-del-proyecto
python3 -m http.server 8000
```

Abrir `http://localhost:8000`. También se puede abrir el archivo con doble clic, pero el servidor local reproduce mejor lo que va a pasar en producción.

**Qué debe verse:** el catálogo de 14 prendas de ejemplo, el aviso amarillo de "Vista de ejemplo" y la etiqueta "Catálogo de demostración" arriba a la derecha.

---

## 1. Subir a GitHub

### Opción A · desde la web (sin instalar nada)

1. Entrar a github.com → **New repository**.
2. Nombre: `A_la_Moda_en_CR` · visibilidad **Public** (importante: el plan gratuito de Vercel no toma repos privados en esta cuenta).
3. Sin README, sin .gitignore, sin licencia. **Create repository**.
4. En el repo vacío: **uploading an existing file** → arrastrar `index.html` y `README.md` → **Commit changes**.

### Opción B · con git

```bash
cd carpeta-del-proyecto
git init -b main
git add index.html README.md
git commit -m "Sitio inicial de A la moda en CR con Seidy"
git remote add origin https://github.com/USUARIO/A_la_Moda_en_CR.git
git push -u origin main
```

Si pide credenciales, usar un token personal (GitHub → Settings → Developer settings → Personal access tokens → Fine-grained, permiso *Contents: Read and write*).

---

## 2. Publicar en Vercel

1. vercel.com → **Add New → Project**.
2. **Import Git Repository** → elegir `A_la_Moda_en_CR`. Autorizar GitHub si lo pide.
3. Configuración:
   - **Framework Preset:** `Other`
   - **Build Command:** vacío
   - **Output Directory:** `.`
   - **Install Command:** vacío
4. **Deploy**. En ~15 segundos queda en `https://a-la-moda-en-cr.vercel.app`.
5. Cada `push` a `main` vuelve a publicar automáticamente.

### Dominio propio

1. Vercel → proyecto → **Settings → Domains** → agregar `alamodaencr.com` y `www.alamodaencr.com`.
2. En el panel DNS del dominio (Cloudflare o el registrador), crear:
   - `A` · `@` · `76.76.21.21`
   - `CNAME` · `www` · `cname.vercel-dns.com`
3. Esperar la emisión del certificado (2–30 minutos).

---

## 3. Conectar Firebase

### 3.1 Crear el proyecto

1. console.firebase.google.com → **Agregar proyecto** → `alamodaencr`.
2. Desactivar Google Analytics (no hace falta).
3. **Compilación → Firestore Database → Crear base de datos** → modo producción → ubicación `nam5`.
4. **Compilación → Storage → Comenzar** → modo producción.
5. **Compilación → Authentication → Comenzar** → proveedor **Correo electrónico/contraseña** → crear el usuario administrador (el correo y la clave de Seidy o del encargado).

### 3.2 Registrar la app y copiar la configuración

1. ⚙️ **Configuración del proyecto → Tus apps → Web** (`</>`).
2. Nombre: `sitio`. No marcar Hosting.
3. Copiar el objeto `firebaseConfig` y pegarlo en `index.html`, en el bloque `FIREBASE_CONFIG` (línea ~330):

```js
const FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "alamodaencr.firebaseapp.com",
  projectId: "alamodaencr",
  storageBucket: "alamodaencr.appspot.com",
  appId: "1:1234567890:web:abc123"
};
```

4. Guardar, hacer commit y push. Vercel republica solo.

### 3.3 Cargar una prenda de prueba

En Firestore → **Crear colección** `prendas` → documento con ID automático:

| Campo | Tipo | Valor |
|---|---|---|
| `nombre` | string | Blusa Perla de Seda |
| `categoria` | string | Blusas |
| `precio` | number | 18900 |
| `color` | string | #c99bb3 |
| `ocasiones` | array | trabajo, evento |
| `estilos` | array | clasico, romantico |
| `stock` | map | XS:1, S:3, M:4, L:2, XL:0 |
| `fotoUrl` | string | (vacío por ahora) |
| `activo` | boolean | true |
| `orden` | number | 1 |

Recargar el sitio: la etiqueta de arriba debe cambiar a **"Conectado a Firebase"**, el aviso amarillo desaparecer y el catálogo mostrar solo esa prenda.

> Si no aparece nada, revisar que `activo` sea `true` y que las reglas estén publicadas (paso siguiente).

### 3.4 Publicar las reglas

Firestore → **Reglas** → pegar y publicar:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function esAdmin() {
      return request.auth != null && request.auth.uid == 'UID_DEL_ADMIN';
    }

    match /prendas/{id} {
      allow read:  if resource.data.activo == true || esAdmin();
      allow write: if esAdmin();
    }

    match /config/{doc} {
      allow read:  if true;
      allow write: if esAdmin();
    }

    match /comentarios/{id} {
      allow create: if request.resource.data.keys().hasOnly(
                        ['nombre','calificacion','texto','fecha','leido','prendaId'])
                    && request.resource.data.texto.size() <= 1000
                    && request.resource.data.calificacion is int
                    && request.resource.data.calificacion >= 1
                    && request.resource.data.calificacion <= 5
                    && request.resource.data.leido == false;
      allow read, update, delete: if esAdmin();
    }

    match /auditoria/{id} {
      allow read, write: if esAdmin();
    }
  }
}
```

`UID_DEL_ADMIN` se copia de **Authentication → Users** (columna *User UID*).

### 3.5 Textos de la tienda

Crear el documento `config/site` para cambiar marca, WhatsApp y encabezado sin tocar código:

| Campo | Tipo | Ejemplo |
|---|---|---|
| `marca` | string | A la moda en CR con Seidy |
| `whatsapp` | string | 50688887777 |
| `hero` | map | `titulo`, `texto` |

---

### 3.6 Crear el usuario del panel

1. Authentication → **Users** → **Add user**.
2. Correo y contraseña de la tienda (ej. `seidy@alamodaencr.com`). Ese correo no necesita existir: es solo el usuario.
3. Copiar el **User UID** de la tabla.
4. En `firestore.rules` **y** `storage.rules`, reemplazar `UID_DEL_ADMIN` por ese UID. Publicar las dos:
   - Firestore → pestaña *Reglas* → pegar → **Publicar**
   - Storage → pestaña *Reglas* → pegar → **Publicar**
5. Entrar a `https://alamodaencr.com/panel` con ese correo y contraseña.

Sin el UID correcto en las reglas, el panel deja entrar pero falla al guardar con `permission-denied`.

## 4. Verificación final

- [ ] El sitio abre en el dominio propio con candado.
- [ ] La etiqueta dice "Conectado a Firebase".
- [ ] Se ve la prenda de prueba con sus tallas y el botón de WhatsApp abre el chat correcto.
- [ ] Enviar un comentario: aparece en Firestore → `comentarios` y además abre WhatsApp.
- [ ] Sin sesión iniciada, escribir en Firestore por REST devuelve `403`.
- [ ] El mensaje de WhatsApp llega con la etiqueta `[web]` (sirve para medir ventas atribuibles).

---

## 5. Usar el panel

`https://alamodaencr.com/panel` (o el dominio que quede). Cuatro pestañas:

| Pestaña | Para qué |
|---|---|
| **Prendas** | crear, editar, ocultar y ordenar; subir foto con compresión automática |
| **Comentarios** | leer lo que llega del sitio y responder por WhatsApp |
| **Sitio** | cambiar nombre, WhatsApp y textos del encabezado |
| **Cambios** | bitácora de quién cambió qué y cuándo |

Si todavía no activaste Storage, el formulario tiene un campo **“…o pegá la URL de una foto ya publicada”**: subís la imagen al repositorio (carpeta `fotos/`) y pegás ahí la dirección. Funciona igual, solo que sin compresión automática.

La foto se comprime en el navegador antes de subirla: si elegís una de 4 MB, se guarda en Storage pesando 150–300 KB. Nunca sube el original, así que el plan gratuito no se agota.

Al reemplazar la foto de una prenda, la anterior se borra de Storage automáticamente.

**Ocultar no borra.** Una prenda oculta queda en la base de datos y se recupera con un clic.
