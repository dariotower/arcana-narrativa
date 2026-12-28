# Arcana Narrativa

Prototipo editorial y escuela digital. GitHub Pages sirve exclusivamente la maqueta sin transacciones ni cuenta real. El portal de usuarios está en `portal/` y solo activa el ingreso en el dominio de Firebase del proyecto o en localhost; la versión de GitHub Pages deshabilita los campos.

## Activación (Firebase Spark, sin habilitar facturación)

1. Crear el proyecto en Firebase, registrar una aplicación web y copiar la configuración pública a `portal/firebase-config.js`. No incluir claves de cuentas de servicio ni tokens privados.
2. Habilitar Authentication > Email/Password. Configurar política de contraseñas de al menos 8 caracteres y protección contra enumeración de emails.
3. Crear Cloud Firestore en modo producción. Desplegar `firestore.rules` antes de probar cuentas. No usar reglas abiertas.
4. En una máquina autenticada con Firebase CLI, elegir el proyecto correcto y desplegar `firebase deploy --only hosting,firestore:rules --project ID_DEL_PROYECTO`.
5. Comprobar registro, verificación, recuperación y acceso al perfil con dos cuentas de prueba de diferentes proveedores. Confirmar que una cuenta no pueda leer ni modificar el perfil de otra.
6. Enlazar el portal de Firebase Hosting desde la maqueta solo después de verificar esos pasos.

La cuenta confirmada crea un documento privado en `users/{uid}`, con nombre y fecha de creación. La dirección de correo y contraseña se gestionan por Firebase Auth. No hay todavía pagos, permisos de productos o datos reales de cursos. El progreso de la maqueta sigue siendo local al navegador.
