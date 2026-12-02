# Seguridad del sitio

## Modelo de amenaza

El sitio es público y estático: cualquiera puede leer el HTML y el `firebaseConfig`. Eso es normal y no es un problema — la `apiKey` de Firebase es un identificador público, no un secreto. Lo que protege los datos son las **reglas** y la **autenticación**.

| Riesgo | Mitigación |
|---|---|
| Alguien edita o borra prendas | `prendas` solo se escribe con sesión del UID administrador |
| Alguien sube archivos al bucket | `storage/prendas` exige sesión y limita a 500 KB de imagen |
| Spam en comentarios | creación pública limitada a campos y tamaños; lectura solo del admin |
| Robo de la cuenta de administrador | contraseña larga + verificación en dos pasos en la cuenta de Google |
| Fuga de la llave de servicio | `serviceAccountKey.json` está en `.gitignore`, nunca se sube |

## Lo que un PIN en el HTML no resuelve

Un PIN escrito en el código fuente es visible para cualquiera que abra el inspector. Por eso el panel usa Firebase Authentication con correo y contraseña, y las reglas verifican el UID.

## Reglas publicadas

- `firestore.rules` y `storage.rules` viven en el repositorio, versionadas.
- Se publican con `firebase deploy --only firestore:rules,storage`.
- El UID del administrador está en el archivo y también en la consola: si se cambia de persona, hay que actualizar ambos.

## Si se compromete la cuenta

1. Authentication → deshabilitar el usuario comprometido.
2. Cambiar la contraseña de la cuenta de Google dueña del proyecto.
3. Revisar `auditoria` para ver qué se modificó y cuándo.
4. Rotar la `apiKey` si hubo exposición del proyecto (Configuración → Web → regenerar).
5. Volver a publicar las reglas.

## Copias de respaldo

Exportar Firestore una vez al mes (Firestore → Importar/Exportar → Exportar) hacia el bucket. Un catálogo de este tamaño pesa kilobytes y el plan gratuito lo cubre.
