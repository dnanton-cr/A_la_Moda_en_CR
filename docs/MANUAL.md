# Manual de trabajo · Sitio web A la Moda en CR con Seidy

**Referencia:** Cotización MB-2026-002
**Versión:** 2.0 · 1 de diciembre de 2026
**Responsable técnico:** Daniel Nantón
**Alcance:** 36 horas de trabajo · 7 fases · entrega en 10 días hábiles

---

## 0. Antes de empezar

### 0.1 Insumos que debe entregar Seidy

Sin estos cinco elementos la fase 1 no arranca. Pedirlos el día de la aceptación, no el día de la entrega.

| # | Insumo | Formato | Quién lo entrega |
|---|---|---|---|
| 1 | Nombre comercial definitivo y logotipo | texto + SVG/PNG | cliente |
| 2 | Número de WhatsApp con código de país | solo dígitos, ej. 50688887777 | cliente |
| 3 | Dominio deseado (o autorización para comprarlo) | texto | cliente |
| 4 | Inventario inicial: nombre, categoría, precio, tallas con stock | hoja de cálculo o lista | cliente |
| 5 | Fotos de cada prenda | JPG/PNG, mínimo 1200 px de ancho | cliente |

### 0.2 Accesos que se solicitan una sola vez

- Cuenta de GitHub del cliente (o acceso al repositorio como colaborador).
- Cuenta de Vercel vinculada a ese GitHub.
- Consola de Firebase del proyecto (rol Owner).
- Panel DNS del dominio (Cloudflare recomendado).
- Cuenta de Instagram y página de Facebook de la tienda (para la fase 6).

Todos los accesos se guardan en un gestor de contraseñas compartido. Nunca en un chat, nunca en el repositorio.

### 0.3 Orden de ejecución y dependencias

```
Fase 1 (infra) --> Fase 2 (datos) --> Fase 3 (sitio) --> Fase 4 (panel)
                         |                                     |
                         +--> Fase 5 (correo, en paralelo) <---+
                                               |
                                     Fase 6 (redes) --> Fase 7 (QA y capacitacion)
```

La fase 5 se puede ejecutar en paralelo con la 3 y la 4 porque solo depende del DNS.

---

## Fase 1 · Infraestructura y publicación (3 h)

### Paso 1.1 Crear el repositorio

```bash
# En la máquina local
mkdir a-la-moda-en-cr && cd a-la-moda-en-cr
git init -b main
git remote add origin https://github.com/dnanton-cr/A_la_Moda_en_CR.git
```

Repositorio **público**: el plan gratuito de Vercel del cliente no despliega repositorios privados.

### Paso 1.2 Estructura de archivos definitiva

```
/
|-- index.html                 # sitio publico
|-- panel/
|   `-- index.html             # panel de administracion
|-- assets/
|   |-- css/site.css
|   |-- js/config.js           # firebaseConfig (publico, no es secreto)
|   |-- js/db.js               # capa de datos
|   |-- js/site.js             # render del catalogo
|   `-- js/panel.js            # logica del panel
|-- docs/
|   |-- MANUAL.md              # este documento
|   |-- SEGURIDAD.md           # reglas y modelo de amenazas
|   `-- USUARIO.md             # manual de una pagina para la tienda
|-- firestore.rules
|-- storage.rules
|-- firebase.json
|-- .gitignore
`-- README.md
```

`.gitignore` mínimo:

```
.DS_Store
node_modules/
*.log
serviceAccountKey.json
.env
```

### Paso 1.3 Publicar en Vercel

1. vercel.com/new → importar `A_la_Moda_en_CR`.
2. Framework preset: **Other**. Build command: vacío. Output directory: `.`.
3. Deploy. Verificar que `https://a-la-moda-en-cr.vercel.app` carga el sitio.
4. Settings → Git: confirmar que cada push a `main` dispara deploy automático.

No hay build: el sitio es HTML/CSS/JS estático. Eso significa despliegues de ~10 segundos y cero mantenimiento de dependencias.

### Paso 1.4 Dominio y DNS

1. Comprar el dominio (Cloudflare Registrar o Namecheap, ~USD 14/año).
2. En Cloudflare, agregar el dominio y apuntar los nameservers del registrador a Cloudflare.
3. En Vercel → Domains: agregar `alamodaencr.com` y `www.alamodaencr.com`.
4. Crear los registros que Vercel indique: `A 76.76.21.21` para el ápice y `CNAME cname.vercel-dns.com` para `www`.
5. En Cloudflare, esos dos registros van con la nube **gris** (DNS only), no naranja, hasta que el certificado esté emitido.

### Verificación de la fase 1

- [ ] `curl -I https://alamodaencr.com` devuelve `200` y `server: Vercel`.
- [ ] `https://www.alamodaencr.com` redirige al dominio sin `www` (o al revés, pero uno solo).
- [ ] El certificado es válido y no muestra advertencias en móvil.
- [ ] Un push de prueba a `main` genera un deploy nuevo en menos de 2 minutos.

---

## Fase 2 · Firebase: datos, fotos y acceso (5 h)

### Paso 2.1 Crear el proyecto

1. console.firebase.google.com → **Agregar proyecto** → nombre `alamodaencr`.
2. Google Analytics: **desactivado** (no se necesita y complica el consentimiento).
3. Ubicación de Firestore: `nam5` (multirregión, mejor disponibilidad). Es permanente: no se puede cambiar después.

### Paso 2.2 Habilitar servicios

| Servicio | Configuración |
|---|---|
| Firestore | Modo producción (reglas cerradas), luego se publican las del paso 2.5 |
| Storage | Bucket por defecto, reglas cerradas |
| Authentication | Proveedor **Correo electrónico/contraseña**, un solo usuario |

### Paso 2.3 Registrar la app web y guardar la configuración

Consola → Configuración del proyecto → Tus apps → Web. Copiar el objeto en `assets/js/config.js`:

```js
export const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "alamodaencr.firebaseapp.com",
  projectId: "alamodaencr",
  storageBucket: "alamodaencr.appspot.com",
  messagingSenderId: "000000000000",
  appId: "1:000000000000:web:abcdef"
};
```

La `apiKey` es pública por diseño. Lo que protege los datos son las reglas y la autenticación, no el secreto de esa llave.

### Paso 2.4 Modelo de datos

```
prendas/{id}
  nombre        string
  categoria     string        # Vestidos | Blusas | Pantalones | Faldas | Abrigos
  precio        number        # colones, entero, sin decimales
  color         string        # hex, para el fondo de la tarjeta
  ocasiones     array<string> # trabajo | casual | noche | evento
  estilos       array<string> # clasico | moderno | romantico | deportivo
  stock         map           # { XS: 2, S: 4, M: 5, L: 3, XL: 0 }
  fotoUrl       string        # URL de descarga de Storage
  fotoPath      string        # ruta interna, para poder borrar la anterior
  activo        boolean       # false = oculta (borrado lógico)
  orden         number        # orden manual en el catálogo
  creadoEn      timestamp
  actualizadoEn timestamp

comentarios/{id}
  nombre        string
  calificacion  number        # 1..5
  texto         string        # máximo 1000 caracteres
  fecha         timestamp
  leido         boolean
  prendaId      string|null

config/site
  marca         string
  whatsapp      string
  hero          map           # { titulo, texto }
  categorias    array<string>
  tallas        array<string>

auditoria/{id}
  uid, accion, coleccion, docId, antes, despues, fecha
```

Decisiones que ahorran dinero y problemas:

- **Sin índices compuestos.** La consulta del sitio es `where('activo','==',true)` y el orden se resuelve en JavaScript. Un índice compuesto obliga a mantenerlo y a veces a plan de pago.
- **Un solo documento `config/site`** en vez de decenas de claves sueltas: una lectura por visita en lugar de muchas.
- **`activo: false` en vez de borrar**: si alguien se equivoca, se recupera en un clic.

### Paso 2.5 Reglas de seguridad

`firestore.rules`:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function esAdmin() {
      return request.auth != null && request.auth.uid == 'UID_DEL_ADMIN';
    }

    match /prendas/{id} {
      allow read:   if resource.data.activo == true || esAdmin();
      allow write:  if esAdmin();
    }

    match /config/{doc} {
      allow read:   if true;
      allow write:  if esAdmin();
    }

    match /comentarios/{id} {
      allow create: if request.resource.data.keys().hasOnly(
                        ['nombre','calificacion','texto','fecha','leido','prendaId'])
                    && request.resource.data.nombre.size() <= 80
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

Reemplazar `UID_DEL_ADMIN` por el UID real que aparece en Authentication → Users. Es un identificador público, no un secreto: aunque se conozca, sin la contraseña no sirve.

`storage.rules`:

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /prendas/{prendaId}/{archivo} {
      allow read:  if true;
      allow write: if request.auth != null
                   && request.auth.uid == 'UID_DEL_ADMIN'
                   && request.resource.size < 500 * 1024
                   && request.resource.contentType.matches('image/.*');
    }
    match /{allPaths=**} {
      allow read, write: if false;
    }
  }
}
```

### Paso 2.6 Publicar reglas y sembrar datos

```bash
npm i -g firebase-tools
firebase login
firebase use --add            # seleccionar alamodaencr
firebase deploy --only firestore:rules,storage
```

Carga inicial del inventario: script `scripts/seed.mjs` con el Admin SDK, usando una clave de servicio que **nunca** se sube al repositorio.

### Verificación de la fase 2

- [ ] Sin sesión iniciada, `GET` a `prendas` devuelve solo las activas.
- [ ] Sin sesión, un `POST` a `comentarios` con `texto` de 2000 caracteres es **rechazado**.
- [ ] Sin sesión, un `PATCH` a cualquier prenda es **rechazado**.
- [ ] Con sesión de admin, crear una prenda de prueba funciona y se ve en la consola.
- [ ] Subir una imagen de 4 MB a Storage es rechazado por la regla de tamaño.

---

## Fase 3 · Refactor del sitio (7 h)

### Paso 3.1 Qué se conserva y qué cambia

Se conserva: diseño, tipografía, test de perfil de 4 preguntas, puntuación de coincidencia, filtros, tarjetas y enlaces de WhatsApp.

Cambia: el arreglo `PRODUCTOS` incrustado en el HTML se reemplaza por datos de Firestore, y se agrega una imagen real cuando existe (con el SVG como respaldo).

### Paso 3.2 Capa de datos (`assets/js/db.js`)

```js
import { initializeApp } from
  "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { getFirestore, collection, getDocs, query, where, addDoc,
         serverTimestamp } from
  "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";
import { firebaseConfig } from "./config.js";

const app = initializeApp(firebaseConfig);
export const db = getFirestore(app);

export async function cargarPrendas() {
  const q = query(collection(db, "prendas"), where("activo", "==", true));
  const snap = await getDocs(q);
  return snap.docs
    .map(d => ({ id: d.id, ...d.data() }))
    .sort((a, b) => (a.orden ?? 999) - (b.orden ?? 999));
}

export async function cargarConfig() {
  const { doc, getDoc } = await import(
    "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js");
  const s = await getDoc(doc(db, "config", "site"));
  return s.exists() ? s.data() : null;
}

export function guardarComentario(c) {
  return addDoc(collection(db, "comentarios"), {
    ...c, fecha: serverTimestamp(), leido: false
  });
}
```

### Paso 3.3 Respaldo cuando falla la red

El sitio no puede quedar en blanco si Firestore no responde. Regla de implementación:

```js
let PRENDAS = [];
try {
  PRENDAS = await cargarPrendas();
} catch (e) {
  console.warn("Firestore no disponible, usando datos locales", e);
  PRENDAS = PRODUCTOS_DEMO;          // el arreglo actual, tal cual
  document.getElementById("aviso").hidden = false;  // aviso discreto
}
```

Ese respaldo también sirve para el desarrollo local, donde no siempre hay red.

### Paso 3.4 Imagen real con respaldo SVG

```js
function arte(p) {
  if (p.fotoUrl) {
    return `<div class="art"><img src="${p.fotoUrl}" alt="${p.nombre}"
             loading="lazy" width="400" height="300"
             style="object-fit:cover;width:100%;height:100%"></div>`;
  }
  return arteSVG(p);   // función actual con SHAPES
}
```

`loading="lazy"` es obligatorio: sin eso, 20 fotos se descargan de golpe y el consumo de Storage se dispara.

### Paso 3.5 Comentarios: doble destino

El formulario hace dos cosas, en este orden:

1. Guarda en `comentarios` (para que la tienda lo vea en el panel).
2. Abre WhatsApp con el mensaje prellenado (para responder de inmediato).

Si el guardado falla, **igual** abre WhatsApp: la venta no se pierde por un error de base de datos.

### Paso 3.6 SEO, accesibilidad y rendimiento

- `<title>` y `<meta name="description">` únicos, dentro del `<head>` (el archivo original los tenía en el `<body>`).
- Open Graph: `og:title`, `og:description`, `og:image` (una foto de 1200×630).
- `robots.txt` y `sitemap.xml` en la raíz.
- Contraste mínimo 4.5:1; foco visible en todos los controles (ya existe `:focus-visible`).
- `alt` descriptivo en cada foto; `aria-label` en los botones de talla.
- Preconectar a `firestore.googleapis.com` y a `wa.me`.

### Verificación de la fase 3

- [ ] Con 20 prendas, la página muestra 20 tarjetas y el contador dice "20 prendas".
- [ ] Desactivar una prenda en la consola la hace desaparecer del sitio al recargar.
- [ ] Con la red desactivada en DevTools, el sitio carga con los datos de respaldo y muestra el aviso.
- [ ] Lighthouse móvil: rendimiento ≥ 90, accesibilidad ≥ 90, SEO ≥ 90.
- [ ] Todas las combinaciones del test de perfil producen una selección coherente (probar talla sin stock).

---

## Fase 4 · Panel de administración (10 h)

### Paso 4.1 Acceso

- Ruta: `/panel` (no enlazada desde el sitio público; `noindex`).
- Login con correo y contraseña de Firebase Auth. Sin registro público.
- Persistencia de sesión: `browserLocalPersistence` para no pedir contraseña cada vez.
- Cierre de sesión automático tras 30 minutos de inactividad.

Un PIN en el HTML no es seguridad: cualquiera lo lee. Por eso el panel usa autenticación real.

### Paso 4.2 Formulario de prenda

Campos y validaciones:

| Campo | Control | Validación |
|---|---|---|
| Nombre | texto | obligatorio, ≤ 60 caracteres |
| Categoría | select desde `config/site` | obligatoria |
| Precio | número | entero > 0, ≤ 999.999 |
| Color | selector de color | hex válido |
| Ocasiones | casillas | al menos una |
| Estilos | casillas | al menos uno |
| Stock | 5 números (XS–XL) | entero 0–99 |
| Foto | archivo | ≤ 10 MB en origen, se comprime a ≤ 300 KB |
| Activo | interruptor | por defecto sí |

### Paso 4.3 Compresión de la foto en el navegador

Esto es lo que mantiene el sitio gratis. Sin compresión, 20 fotos de celular consumen 10 veces más transferencia.

```js
async function comprimir(file, maxAncho = 1200, calidad = 0.82) {
  const bmp = await createImageBitmap(file);
  const escala = Math.min(1, maxAncho / bmp.width);
  const c = document.createElement("canvas");
  c.width  = Math.round(bmp.width  * escala);
  c.height = Math.round(bmp.height * escala);
  c.getContext("2d").drawImage(bmp, 0, 0, c.width, c.height);
  let blob = await new Promise(r => c.toBlob(r, "image/webp", calidad));
  if (!blob) blob = await new Promise(r => c.toBlob(r, "image/jpeg", calidad));
  return blob;
}
```

Flujo de subida:

1. Comprimir.
2. `uploadBytes()` a `prendas/{id}/{timestamp}.webp`.
3. `getDownloadURL()`.
4. Guardar `fotoUrl` y `fotoPath` en el documento.
5. Si había foto anterior, `deleteObject()` sobre el `fotoPath` viejo.

El paso 5 es obligatorio: sin él, el bucket crece con fotos huérfanas.

### Paso 4.4 Borrado lógico y auditoría

- "Eliminar" pone `activo: false`. No borra el documento ni la foto.
- Cada escritura registra en `auditoria`: quién, qué documento, valores antes y después, fecha.
- La bitácora se lee en el panel (últimos 50 cambios). Sirve para saber si la persona contratada está haciendo el trabajo y para deshacer errores.

### Paso 4.5 Bandeja de comentarios

- Lista ordenada por fecha, con badge de no leídos.
- Botón "Responder por WhatsApp" que abre el chat con el texto prellenado.
- Marcar como leído (actualiza `leido: true`).

### Paso 4.6 Textos y precios sin tocar código

Una pestaña "Sitio" edita `config/site`: marca, número de WhatsApp, título y texto del hero. Al guardar, el sitio público refleja el cambio en la siguiente carga. Los precios se editan prenda por prenda en el formulario.

### Verificación de la fase 4

- [ ] Subir una foto de 4 MB produce un archivo final de 150–300 KB en Storage.
- [ ] Reemplazar la foto de una prenda borra el archivo anterior (el bucket no crece).
- [ ] Guardar sin nombre o con precio 0 muestra error y no escribe nada.
- [ ] Desactivar una prenda no borra su documento ni su foto.
- [ ] La auditoría registra el cambio con el valor anterior y el nuevo.
- [ ] Cerrar sesión y entrar a `/panel` redirige al login.
- [ ] Desde otro navegador sin sesión, escribir en Firestore por REST devuelve 403.

---

## Fase 5 · Correo corporativo (2 h)

### Paso 5.1 Alta en Zoho Mail

1. zoho.com/mail → plan **Lite** (USD 1/usuario/mes).
2. Agregar dominio `alamodaencr.com`.
3. Verificar propiedad con el TXT que Zoho entrega.

### Paso 5.2 Registros DNS (en Cloudflare, todos con nube gris)

| Tipo | Nombre | Valor | Prioridad |
|---|---|---|---|
| MX | `@` | `mx.zoho.com` | 10 |
| MX | `@` | `mx2.zoho.com` | 20 |
| MX | `@` | `mx3.zoho.com` | 50 |
| TXT | `@` | `v=spf1 include:zoho.com ~all` | — |
| TXT | `zoho._domainkey` | el valor que da Zoho (DKIM) | — |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:dmarc@alamodaencr.com` | — |
| CNAME | `mail` | `business.zoho.com` | — |

Un solo registro SPF por dominio. Si ya existe otro, se fusiona; dos registros SPF hacen fallar la validación.

### Paso 5.3 Buzones y alias

- `hola@alamodaencr.com` (principal, público)
- `pedidos@alamodaencr.com` (alias del principal, para la sección de pedidos)
- `dmarc@alamodaencr.com` (solo reportes)

Configurar firma con logo, teléfono y enlaces a redes.

### Paso 5.4 Aviso de comentarios nuevos

Dos opciones, ambas sin costo:

- **Simple:** el panel muestra el badge de no leídos; la tienda revisa una vez al día.
- **Automático:** regla de reenvío en Zoho + un cron de Hermes que consulta Firestore cada mañana y avisa por Telegram.

### Verificación de la fase 5

- [ ] Enviar desde `hola@` a un Gmail: llega a la bandeja de entrada, no a spam.
- [ ] El correo pasa la validación de SPF, DKIM y DMARC (probar en mail-tester.com, puntaje ≥ 9/10).
- [ ] Responder a ese correo vuelve correctamente a `hola@`.
- [ ] `pedidos@` recibe en el buzón principal.

---

## Fase 6 · Redes sociales: identidad y arranque (6 h)

### Paso 6.1 Perfiles

| Plataforma | Configuración mínima |
|---|---|
| Instagram | cuenta profesional (empresa), categoría "Tienda de ropa", bio con propuesta de valor, enlace al sitio, botón de WhatsApp |
| Facebook | página vinculada a Instagram, misma foto y portada, horario y ubicación |
| WhatsApp Business | perfil con catálogo, mensaje de bienvenida y respuestas rápidas |

### Paso 6.2 Identidad visual

Cinco plantillas reutilizables, en formato 1080×1350 (feed) y 1080×1920 (historias):

1. Prenda nueva (foto + nombre + precio).
2. Detalle de tela o textura.
3. Cita o frase de marca.
4. Antes/después de un look.
5. Anuncio de promoción o nuevo horario.

Generadas con HTML/CSS a PNG: son deterministas, no dependen de que una IA escriba bien el texto y se pueden repetir cuantas veces haga falta.

### Paso 6.3 Calendario del primer mes

16 publicaciones, cuatro por semana, rotando los seis pilares: prenda nueva, cómo combinarla, detrás de cámara, clienta real, educativo y oferta.

Flujo de trabajo semanal:

1. Lunes 8:00 — Hermes arma los cuatro textos y los prompts de imagen.
2. Llegan por Telegram con las fotos sugeridas.
3. Aprobación o corrección del cliente en el mismo chat.
4. Programación en Meta Business Suite (gratis, 30 días por adelantado).
5. Viernes — reporte breve: alcance, guardados, mensajes recibidos.

**No se automatiza la publicación.** Los bots de publicación violan los términos de Meta y arriesgan la cuenta, que es el activo más caro de recuperar. La automatización se queda en la generación y la programación.

### Verificación de la fase 6

- [ ] Los tres perfiles usan el mismo nombre, logo y enlace.
- [ ] Las cinco plantillas se generan con una prenda real de prueba.
- [ ] Las 16 publicaciones del mes están creadas y programadas.
- [ ] El botón de WhatsApp de Instagram abre el chat con el número correcto.

---

## Fase 7 · Pruebas, capacitación y entrega (3 h)

### Paso 7.1 Checklist de aceptación

**Sitio público**

- [ ] Carga correcta en iPhone (Safari), Android (Chrome) y escritorio.
- [ ] Los filtros de categoría, talla y orden funcionan combinados.
- [ ] El test de perfil completo produce una selección coherente.
- [ ] Las tallas agotadas aparecen tachadas y no son seleccionables.
- [ ] Cada botón de WhatsApp abre el chat con el nombre y precio correctos.
- [ ] El formulario de comentarios guarda y además abre WhatsApp.
- [ ] Los enlaces del pie y la política de privacidad funcionan.

**Panel**

- [ ] Crear, editar y desactivar una prenda.
- [ ] Subir foto pesada y verificar compresión.
- [ ] Cambiar el número de WhatsApp en `config` y verlo reflejado en el sitio.
- [ ] Leer y marcar un comentario como leído.
- [ ] Cerrar sesión deja el panel inaccesible.

**Seguridad**

- [ ] Escritura anónima rechazada en Firestore (403).
- [ ] Subida anónima rechazada en Storage.
- [ ] La `apiKey` restringida a los dominios `alamodaencr.com` y `*.vercel.app` en Google Cloud Console.

### Paso 7.2 Documentación que se entrega

- `docs/MANUAL.md` — este documento.
- `docs/USUARIO.md` — una página: cómo subir una prenda, cómo cambiar un precio, qué hacer si una foto no carga.
- `docs/SEGURIDAD.md` — modelo de amenazas, reglas y qué hacer ante un incidente.
- Video de 10 minutos grabado en pantalla mostrando el panel.
- Inventario de credenciales en el gestor de contraseñas compartido.

### Paso 7.3 Capacitación (60 minutos)

| Minutos | Contenido |
|---|---|
| 0–10 | Panorama: qué es el sitio, qué es el panel, dónde vive cada cosa |
| 10–30 | Práctica guiada: crear una prenda, subir foto, cambiar precio |
| 30–45 | Comentarios, textos del sitio y borrado lógico |
| 45–55 | Qué hacer si algo falla: los tres casos frecuentes |
| 55–60 | Credenciales, a quién avisar, garantía de 30 días |

### Paso 7.4 Cierre

- Acta de aceptación firmada (mismo formato de la cotización).
- Etiqueta `v1.0` en GitHub.
- Respaldo de Firestore exportado a Storage.
- Programar revisión a los 30 días: cuotas de Firebase, fotos pesadas, errores en consola.

---

## Anexo A · Costos de operación

El modelo separa tres cosas que no deben mezclarse: lo que se compra a terceros, lo que cuesta el uso del sitio y lo que se cobra por el trabajo.

### A.1 Desembolso a terceros (lo paga Seidy directo al proveedor, sin margen)

| Concepto | Anual | Detalle |
|---|---|---|
| Dominio `alamodaencr.com` | USD 14 | renovación anual |
| Correo Zoho (2 buzones) | USD 24 | USD 1 por usuario/mes |
| Imágenes con IA (Replicate) | USD 6 | 20 gráficos/mes a USD 0,025 |
| **Total año 1** | **USD 44** (unos 19.600 colones) | |

Vercel, Firebase, GitHub y Cloudflare no aparecen porque su plan gratuito cubre este proyecto (ver Anexo B).

### A.2 Uso del sitio

| Concepto | Costo | Nota |
|---|---|---|
| Hosting y transferencia | USD 0 | Vercel Hobby |
| Base de datos y fotos | USD 0 | Firestore + Storage, dentro de cuota |
| Certificado SSL | USD 0 | incluido en Vercel |
| **Total uso** | **USD 0/mes** | |

### A.3 Honorarios

- **Entrada:** USD 0.
- **Comisión:** 10% de las ventas atribuibles al sitio, mes vencido.
- **Piso:** USD 25 desde el cuarto mes (los tres primeros son de medición y no se cobran si no hay ventas).
- **Techo:** USD 150 mensuales.
- **Cubre:** mantenimiento (una sesión al mes), monitoreo, respaldos, soporte por WhatsApp en horario hábil y el reporte mensual de atribución.

### A.4 Atribución de ventas

Un pedido es atribuible cuando cumple al menos uno de estos tres criterios:

1. El mensaje de WhatsApp llegó con la etiqueta `[web]` que genera el sitio.
2. La clienta usó el cupón `SEIDY10`, visible solo en el sitio.
3. Seidy registró el origen "web" al cerrar la venta en el panel.

La conciliación se hace entre el día 1 y el 5 de cada mes comparando los tres registros. Si una venta no aparece en ninguno, no se factura.


## Anexo B · Umbrales donde deja de ser gratis

| Recurso | Límite del plan gratuito | Se alcanza con |
|---|---|---|
| Descarga de Storage | 1 GB/día | ~650 visitas/día con fotos de 300 KB |
| Lecturas de Firestore | 50.000/día | ~2.400 visitas/día |
| Transferencia de Vercel | 100 GB/mes | ~50.000 visitas/mes |
| Almacenamiento | 5 GB | ~16.000 fotos de 300 KB |

El primero que se agota es la descarga de fotos. Si eso pasa, la solución más barata es mover las imágenes al repositorio y servirlas desde Vercel, que tiene 30 veces más margen.

## Anexo C · Riesgos y mitigación

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Fotos subidas sin comprimir | Factura de Firebase | Compresión obligatoria en el panel + regla de 500 KB |
| Una sola persona con los accesos | Pérdida total de control | Gestor de contraseñas compartido con el cliente como titular |
| Cambio de política de Meta | Publicación manual | Copias locales de copies y calendario en el repositorio |
| Firestore caído | Sitio en blanco | Datos de respaldo incrustados + aviso al usuario |
| Dominio vencido | Sitio y correo caen | Renovación automática + recordatorio 30 días antes |
| Personal sin capacitación | Errores de inventario | Manual de una página + video + garantía de 30 días |

---

**Fin del manual · A la Moda en CR con Seidy · v2.0**
