## Plan de Seguridad

Documento que describe las políticas de seguridad del proyecto, la autenticación y la autorización, los logs de auditoría y los casos de prueba de seguridad. Los tres casos obligatorios (contraseña débil → 400, sin token → 401, editar reserva ajena → 403 con registro en el log) dieron PASS el 09/12/2026. Quedan pendientes: llamar al logout desde la app, cifrar el token en el teléfono, limitar el HTTP al entorno local y limitar los intentos de login.

🔗 [Plan de Seguridad](https://docs.google.com/document/d/1kaECfVsoTIL7tkIVpDLrLhxmC4bcxIYaGIPVmoBiXKY/edit)

## Tabla Requerimiento ↔ Política

Planilla que relaciona los requerimientos funcionales y las reglas de negocio con el riesgo, la política de seguridad aplicada y su evidencia en el proyecto.

🔗 [Tabla Requerimiento ↔ Política](https://docs.google.com/spreadsheets/d/1qK79wUxvwGpYr_Dl91Xlj9tqvHHwsSw5TbEOgV4GemA/edit)

## Commits y Pull Requests de seguridad

Cambios del repositorio donde se implementan la autenticación JWT, los permisos por rol y propiedad, y los registros de seguridad.

- 🔗 [PR #27 - Login y registro](https://github.com/ISPC-2026-proyecto-de-mesa-examinadoras/ISPC-2026-SmartBooking/pull/27)
- 🔗 [PR #30 - Creación de backend](https://github.com/ISPC-2026-proyecto-de-mesa-examinadoras/ISPC-2026-SmartBooking/pull/30)
- 🔗 [Historial de commits](https://github.com/ISPC-2026-proyecto-de-mesa-examinadoras/ISPC-2026-SmartBooking/commits/develop)

## Video de seguridad

Video donde se muestra el funcionamiento de las medidas de seguridad implementadas.

🔗 [Video de seguridad](https://drive.google.com/drive/folders/1xAkfmIGRs6Xl_3tqClRKAqu1O1P09O1I?usp=sharing)