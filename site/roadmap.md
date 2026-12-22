# Roadmap de producción

Versiones con un PR abierto y sin fecha de producción registrada.

## HRM

| Versión | PR abierto | Estado del PR | Alcance |
| --- | --- | --- | --- |
| 1.5.0 | [#65](https://github.com/FolderITInternal/product-specifications/pull/65) · HRM v1.5.0 release notes | PM_Pending_Adjustments · release | Integración de Benefits en HRM para reemplazar la aplicación legacy, con problemas heredados previstos para próximas iteraciones y riesgos sujetos a validación de QA. Se incluye la actualización a Node 24 para los componentes de esta entrega, excepto Recruitment, y se oculta temporalmente el dashboard de Benefits por rendimiento. |
| 1.5.1 | [#73](https://github.com/FolderITInternal/product-specifications/pull/73) · HRM v1.5.1 release notes | release | HRM v1.5.1 reúne cuatro correcciones de Benefits detectadas durante las pruebas de v1.5.0. La entrega cubre el indicador de carga y el límite de 25 MB en adjuntos, el ingreso de símbolos en el monto estimado y la validación de requisitos actualizados del beneficio al procesar órdenes existentes. Los cuatro tickets están en READY FOR QA. |

## Recruitment

| Versión | PR abierto | Estado del PR | Alcance |
| --- | --- | --- | --- |
| 1.5.0 | [#61](https://github.com/FolderITInternal/product-specifications/pull/61) · RecruitSystem v1.5.0 release notes | PM_Pending_Adjustments · release | La versión mejora la edición de notas, la validación de fechas de posiciones, los mensajes de error y las notificaciones. El listado de candidatos incorpora desplazamiento horizontal y corrige la paginación y los reintentos. También actualiza la consulta de contratos en Employees, refuerza la protección de las sesiones y vuelve a habilitar reCAPTCHA para las pruebas en staging. |
| 1.5.1 | [#66](https://github.com/FolderITInternal/product-specifications/pull/66) · RecruitSystem v1.5.1 release notes | PM_Pending_Adjustments · release | La versión corrige el desplazamiento del encabezado **Name** en la tabla de candidatos en vistas responsivas. El encabezado debe permanecer fijo mientras se desplazan las demás columnas. |
| 1.6.0 | [#68](https://github.com/FolderITInternal/product-specifications/pull/68) · RecruitSystem v1.6.0 release notes | release | RecruitSystem v1.6.0 reúne cambios en contratación, almacenamiento y consulta de CV, gestión de entrevistadores y permisos, y el flujo de postulaciones. También incluye correcciones en perfiles, fechas de posiciones, notas y navegación, además del recorrido de Estructura y la vuelta al listado desde Careers. En Jira, los 18 tickets figuran como listos para QA. |
