# HiberCat · Política de privacidad

Última actualización el 11 de diciembre de 2026

Esta política se aplica a HiberCat para Android (`app.hibercat`), ofrecida por Seoki Apps.

## Información tratada en el dispositivo

- **Aplicaciones y almacenamiento** — HiberCat consulta los nombres, iconos, nombres de paquete y estado de ejecución de las aplicaciones instaladas, los identificadores de almacenamiento, las rutas y los tamaños de los archivos. Usa estos datos para mostrar las aplicaciones y el espacio ocupado, abrir aplicaciones y cambiar de almacenamiento a petición del usuario.
- **Archivos trasladados** — Cuando solicitas un traslado, HiberCat lee y copia los archivos. Guarda sus hashes y el estado de la operación en el dispositivo para verificar las copias y reanudar los traslados interrumpidos. El gestor de paquetes de Android se encarga de trasladar la aplicación y sus datos privados.
- **Depuración inalámbrica y Shizuku** — Si eliges la depuración inalámbrica, HiberCat se conecta a un servicio de Android en el dispositivo. Usa el código de vinculación para conectarse y guarda la clave de autenticación en Android Keystore. Si eliges Shizuku, usa el servicio local de Shizuku que has autorizado.

## Transmisión y comunicación de información fuera del dispositivo

Puedes usar HiberCat sin crear una cuenta propia de HiberCat. Sus funciones de gestión de archivos no envían fuera del dispositivo la lista de aplicaciones instaladas, los registros de apertura o traslado que permitan identificar juegos, el contenido, las rutas o los hashes de los archivos ni los códigos de vinculación. Los enlaces a documentos públicos abren GitHub en tu navegador predeterminado. Recibimos consultas por el medio de contacto que elijas.

**Publicidad y opciones de privacidad** — Las versiones con anuncios usan Google AdMob. Para mostrar anuncios, realizar análisis y prevenir fraudes, el SDK de Google Mobile Ads puede tratar la dirección IP y la ubicación aproximada deducida de ella, las interacciones con anuncios y aplicaciones, los datos de diagnóstico y los identificadores de dispositivo o cuenta, como el ID de publicidad. Estos datos se transmiten por una conexión cifrada. En las regiones que exigen elegir opciones de privacidad publicitaria, puedes hacerlo en la pantalla que muestra Google y, cuando corresponda, cambiar la selección en **Apoyar al desarrollador · Quitar anuncios / Premium → Privacidad de los anuncios**. [Privacidad y condiciones de Google](https://policies.google.com/technologies/partner-sites)

**Compra para quitar anuncios** — Google Play procesa el pago único. HiberCat verifica los datos del producto y el estado de compra que proporciona Play y guarda en el dispositivo si se ha activado la eliminación de anuncios. No necesitas introducir en HiberCat el número de tarjeta ni la contraseña de pago. Puedes restaurar la eliminación de anuncios desde el historial de compras de la misma cuenta de Google Play.

**Informes de errores de la beta** — Al enviar un informe o aceptar expresamente el envío automático, se transmiten a seokiapps.com por HTTPS la versión de la aplicación, el nivel de API de Android, el modelo general del dispositivo, las últimas etapas de las operaciones de HiberCat, los códigos de error y su ubicación en el código interno para resolver problemas. Puedes retirar el consentimiento en **Informar de un error**, lo que también cancela los envíos automáticos en espera. Solo el administrador del sitio puede leer los informes originales. Las conexiones de red están sujetas al tratamiento de seguridad y operación del proveedor de alojamiento.

## Conservación y eliminación

Los ajustes, las ubicaciones de inicio y el historial de traslados se guardan en el dispositivo. Al finalizar un traslado se eliminan las copias temporales y los hashes de esa operación. Los archivos temporales de un traslado interrumpido pueden conservarse para reanudarlo. Consulta qué archivos se pueden eliminar en **Gestionar almacenamiento → Gestionar copias temporales**.

Si borras los datos de HiberCat en los ajustes de Android, se eliminan los ajustes de la aplicación y el historial de traslados. Antes de borrarlos, termina los traslados interrumpidos o limpia las copias temporales. Los archivos de juegos ya trasladados y las carpetas de trabajo se guardan separados de los ajustes de la aplicación. Puedes eliminar las vinculaciones de depuración inalámbrica en los ajustes de depuración inalámbrica de Android y revocar el permiso de Shizuku en sus ajustes.

Si aceptas los informes automáticos en la prueba abierta, el estado observado al desconectarse ADB y los diagnósticos inmediatamente anteriores al fallo se guardan en el dispositivo antes de enviarse. Si la aplicación se cierra durante la configuración de la SD o un traslado, al volver a abrirla se registra la última etapa y su progreso. Si repites la misma operación, un número aleatorio generado para esa operación relaciona el registro de interrupción con el resultado.

Los diagnósticos del dispositivo se limitan a los últimos 7 días y cada informe contiene hasta 96 registros. Se eliminan al borrar los datos de la aplicación. El sitio web muestra los informes originales de los últimos 30 días. Los originales caducados se eliminan cuando llega un informe nuevo o el administrador abre la lista. Los ID de recepción, las aplicaciones, las horas y los hashes de los informes se conservan por separado para evitar duplicados y contar los envíos. Puedes solicitar la eliminación de informes recibidos a través del centro de asistencia indicado abajo.

## Consultas de privacidad

Usa el formulario de asistencia de Seoki Apps o el contacto de asistencia de HiberCat en Google Play.

- [Asistencia de Seoki Apps](https://seokiapps.com/ko/support/)
