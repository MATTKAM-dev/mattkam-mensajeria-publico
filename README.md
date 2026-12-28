# MATTKAM · mensajería

Mensajería para conversaciones personales y equipos, con documentos, fotos, reuniones y un módulo de oportunidades laborales habilitado por cuenta.

El proyecto está en un piloto privado de hasta cinco personas. Esta versión pública presenta sus funciones y documentación; el código completo se conserva por separado en un repositorio privado. No hay registro libre.

## Capturas

Capturas reales de una copia aislada con cuentas, mensajes, documentos y claves ficticios. No muestran conversaciones de usuarios ni claves privadas reales.

| MATTKAM · acceso con cuenta propia | MATTKAM · chat cifrado y documento ficticio |
| --- | --- |
| ![MATTKAM · acceso con cuenta propia](capturas/mattkam-acceso.jpg) | ![MATTKAM · chat cifrado y documento ficticio](capturas/mattkam-chat-documentos.jpg) |

![MATTKAM · recuperación con clave ficticia](capturas/mattkam-recuperacion.jpg)

## Funciones del piloto

- Acceso con usuario y contraseña propios de MATTKAM.
- Chats personales, grupos y salas privadas de empresa.
- Fotos y documentos de hasta 5 MB por archivo.
- Cifrado en el dispositivo para los mensajes nuevos de chats preparados, firma del remitente y copia de recuperación cifrada.
- Reuniones compartidas y exportación al calendario.
- Vacantes con filtros y actualización automática en las cuentas habilitadas.
- Aplicación web instalable y notificaciones sujetas al permiso y compatibilidad del dispositivo.

## Documentación

[Guía del piloto](docs/PILOTO.md): uso de chats, documentos, claves y recuperación. Se conserva la documentación funcional del proyecto, adaptada para publicación sin identificadores de cuentas ni configuración interna.

## Límites actuales

Es una PWA; no se distribuye un APK propio. No hay llamadas, galería de fotos ni miniaturas automáticas. Los mensajes anteriores a activar el cifrado, las reuniones y el asistente de vacantes no tienen cifrado de extremo a extremo. El piloto no ofrece las garantías del protocolo Signal, secreto hacia adelante ni rotación automática de claves. La entrega de avisos con Android físicamente bloqueado sigue pendiente de prueba.

## Validación

46 pruebas automatizadas aprobadas en el proyecto de origen. Prueba de navegador con identidades ficticias: dos usuarios, mensaje firmado/cifrado y una foto descargada y descifrada por el destinatario. No se afirma una auditoría externa de esta integración ni validación de producción a gran escala.

Este repositorio documental no incluye código fuente, historial del desarrollo, bases de datos, credenciales, conversaciones ni documentos internos.
