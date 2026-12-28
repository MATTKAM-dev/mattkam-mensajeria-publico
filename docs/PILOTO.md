# MATTKAM · piloto de hasta cinco personas


El piloto funciona mediante una aplicación web instalable con almacenamiento en internet. Incluye mensajería, reuniones, documentos y vacantes. No se distribuye un APK propio.

## Empezar

1. Cerrar y volver a abrir la app para cargar la actualización. No hace falta otro enlace ni reinstalarla.
2. Cada participante debe entrar y abrir **Cifrado y recuperación** para preparar su clave en su propio dispositivo. Abrir sesión por sí solo no crea una clave. No se cambia su contraseña de MATTKAM.
3. Abrir **Cifrado y recuperación**, elegir una frase de al menos doce caracteres y **Exportar copia cifrada**. Guardar el archivo y la frase por separado. No enviarlos juntos por chat. En otro dispositivo, entrar con el mismo usuario e importar esa copia y frase.
4. Los chats nuevos de la interfaz requieren claves de todos sus participantes. En un chat existente, abrir **ⓘ → Cifrar mensajes nuevos**. El historial anterior permanece sin cifrar. La app no permite volver ese chat al envío de texto plano.
5. Usar **＋** junto al cuadro de mensaje para una foto o archivo de hasta 5 MB. Se cifra antes de subirse. El receptor pulsa la tarjeta para descargarlo y descifrarlo; las fotos se entregan como archivos, sin galería o miniaturas automáticas por ahora.

Si aparece que falta una clave, esa persona debe abrir Cifrado y recuperación en la app actualizada primero. Si aparece que el dispositivo necesita recuperación, importar la copia existente: no se reemplaza la clave registrada ni se restablece automáticamente. Borrar los datos del navegador sin copia puede hacer irrecuperable el contenido cifrado. En equipos compartidos usar perfiles de navegador separados.

## Empresa y personas externas

La persona administradora puede abrir **Nueva conversación**, seleccionar **Sala privada de empresa**, poner el nombre y participantes (hasta cuatro personas adicionales). Sólo los incluidos pueden consultar esa sala y sus archivos. En ⓘ puede retirar participantes; pierden el acceso posterior desde el servidor. Esto no borra lo que ya recibieron o copiaron.

Los otros usuarios pueden mantener chats personales independientes. No hay registro abierto ni acceso automático de un tercero al equipo. Las salas de empresa aparecen identificadas en su información. Administración del piloto asignada a una cuenta designada; no se añadió un panel de administración público ni un selector para autoactivar Vacantes.

## Qué protege el cifrado

Mensajes nuevos de chats cifrados y archivos: OpenPGP.js 6.3.0, cifrado para las claves públicas de los participantes y firma del remitente; descifrado/verificación en el dispositivo. El servidor guarda el texto cifrado, las claves públicas y metadatos de entrega, participantes, tamaño y fecha. Los nombres de archivos viajan dentro del mensaje cifrado. La clave privada se conserva en IndexedDB, envuelta mediante una clave Web Crypto local no exportable; la copia de recuperación se protege con la frase elegida.

Comparar por otro medio las huellas que muestra ⓘ. Se recuerda la primera clave observada y se bloquea su sustitución automática. Esto no proporciona un directorio de claves independiente ni las garantías del protocolo Signal; no ofrece secreto hacia adelante o rotación automática de claves. Una clave privada comprometida puede permitir leer el historial dirigido a ella. Un dispositivo, navegador o código web comprometido también puede acceder al contenido descifrado. No presentar el piloto como una auditoría criptográfica externa ni como una app equivalente a Signal.

El historial anterior, el asistente/bot de Vacantes y los datos de reuniones continúan sin E2EE y pueden ser consultables por administración del alojamiento. Los autores de las dependencias no reciben acceso por usar su código. El proveedor sigue procesando metadatos e infraestructura. Los avisos push son genéricos y pueden pasar por el proveedor de notificaciones del navegador.

## Límites y comprobaciones

- Hasta cinco participantes por sala; registro libre cerrado. Se mantienen las cuentas autorizadas para las pruebas.
- Archivo original: 5 MB máximo; subida cifrada: 6 MB máximo. Cuota de almacenamiento cifrado: 100 MB por persona y 250 MB en todo el piloto. No hay compresión de fotos, galería, antivirus de contenido ni llamadas.
- Las subidas que no terminan de enviarse pueden consumir cuota; no hay todavía un panel de limpieza o retención. No se prometen almacenamiento ilimitado ni gratuidad permanente del proveedor.
- Los cambios de participantes invalidan los mensajes preparados con una lista anterior; el cliente debe cifrarlos otra vez. Los miembros retirados no reciben las claves de los envíos posteriores desde clientes actualizados.
- Las notificaciones Web Push ya existentes se conservan; entrega real con Android bloqueado sigue pendiente de prueba física.
- Pruebas automatizadas de API, recuperación y almacenamiento local con datos ficticios; navegador aislado comprobó dos usuarios, mensaje cifrado con firma verificada, subida de una foto y descarga descifrada por el destinatario. No se usaron conversaciones reales para esas pruebas.

