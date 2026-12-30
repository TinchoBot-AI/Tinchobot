# Estado de TinchoBot V2

Actualizado el 30 de diciembre de 2026.

## Qué encontrás en este repositorio

Presentación del producto V2, documentación pública, capturas con datos de demostración y un roadmap de apertura. **No contiene el código de la aplicación, imágenes ejecutables, instaladores, firmware ni una distribución del motor.**

V2 existe como producto con implementación acompañada. Eso es distinto de disponer de una versión open source instalable desde este repositorio.

## Cómo leer las capacidades

| Estado | Qué significa |
| --- | --- |
| Implementado en V2 | Existe en el producto; requiere una instalación y los permisos correspondientes. |
| Configurable | Requiere preparar conexiones, credenciales, modelos o perfiles para ese alcance. |
| Validación específica | Hay comprobaciones para un caso; no implica compatibilidad universal ni aceptación de todos los usos. |
| En desarrollo | Es una dirección de trabajo; no se presenta como función lista para utilizar. |

La comprobación técnica y la aceptación del resultado por la persona responsable son pasos diferentes.

## Situación por área

- **Consola y equipo IA:** conversación, contexto por proyecto, pedidos y revisión disponibles en V2.
- **Primeros pasos:** recorrido guiado y manual integrado disponibles.
- **Conexiones:** alcance concreto según proveedor, permisos y configuración; consultar la [matriz](FUNCIONALIDADES.md#conexiones).
- **Reuniones:** preparación, modos de participación y resultados revisables implementados. Hay evidencia de un piloto controlado en Google Meet; las pruebas de voz, Teams/Zoom y cada cliente deben verificarse por separado. No se declara validación general de voz en producción.
- **Dispositivos:** inventario y vinculación del núcleo implementados y verificados técnicamente. Adaptadores físicos y uso de sensores en desarrollo; la aceptación de una instalación se confirma aparte.
- **Apps:** web y web móvil disponibles en el producto. [TinchoBot para iPhone](https://apps.apple.com/us/app/tinchobot/id6840972791) está disponible con una demo simulada. Para usar datos reales se requiere una cuenta y un servidor V2 configurado. Android mediante instalación directa coordinada, sin publicación en Google Play anunciada. No se ofrece descarga de ninguna app desde este repositorio.
- **Código público:** pendiente de publicación y licencia. No hay release open source instalable.

## Lo que todavía no prometemos

No se garantiza que cualquier pedido se ejecute solo, que todas las conexiones estén habilitadas al instalar, que toda la IA funcione offline o que un tipo de dispositivo implique compatibilidad física. Las acciones dependen del alcance configurado y de las decisiones humanas correspondientes.

## Apertura y licencia

La intención es hacer TinchoBot open source. **La licencia de software todavía no está definida/publicada en este repositorio.** Que estos documentos sean visibles en GitHub no concede por sí mismo una licencia del motor ni implica que sus dependencias puedan redistribuirse en bloque. Los términos de reutilización de documentación y recursos de marca también se aclararán al preparar la publicación.

No hay fechas de disponibilidad comprometidas. [Pasos hacia la publicación](ROADMAP.md).

[Volver al inicio](../README.md)
