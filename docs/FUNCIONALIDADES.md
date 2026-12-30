# Funcionalidades de TinchoBot V2

Estado documental: 30 de diciembre de 2026. Este documento describe el producto V2; el código no está publicado en este repositorio.

## Conversación, contexto y trabajo

| Área | Alcance actual | Condiciones y límites |
| --- | --- | --- |
| Conversación | Consultas y orientación desde la consola. | Modelo configurado; no habilita por sí misma todas las herramientas. |
| Empresa y proyectos | Contexto seleccionado y acceso según organización, proyecto y rol. | Las fuentes no conceden permisos operativos. |
| Pedidos | Objetivo, alcance, preguntas, criterios, seguimiento y revisión. | Una idea necesita definición antes de convertirse en ejecución. |
| Equipo IA | Tincho coordina; Análisis, Sistemas y Calidad aportan según el caso. | No se promete que todos los roles participen en cada pedido ni administración autónoma de infraestructura. |
| Documentos e informes | Lectura contextual, referencias y preparación de entregas. | Dependen de las fuentes autorizadas y de su calidad. |
| Desarrollo | Propuestas de cambios y pruebas mediante perfiles de desarrollo configurados. | El alcance se limita a la copia y archivos habilitados; no concede despliegue o acceso a producción. |
| Agentes | Preparación de agentes en borrador mediante la conexión correspondiente. | Un borrador no publica ni activa un agente. |
| Primeros pasos | Recorrido guiado de cinco etapas y manual dentro de la consola. | La instalación y el acceso se coordinan previamente. |

## Conexiones

| Conexión | Alcance documentado | Qué debe revisarse |
| --- | --- | --- |
| Google Drive | Lectura de fuentes y citas. | Cuenta, documentos y permisos seleccionados. |
| Google Sheets | Lectura y entregas dentro del alcance configurado. | Hoja, operación y autorización correspondiente. |
| Gmail | Acceso configurado y envíos con confirmación. | Destinatarios, contenido y autorización; un resultado incierto se concilia antes de repetir. |
| Notion | Lectura contextual. | Acceso a las páginas y fuentes elegidas. |
| WhatsApp | Lectura, registro y clasificación dentro de la conexión autorizada. | No equivale a habilitar envíos automáticos. |
| 0música | Preparación de agentes en borrador. | No implica publicación o activación. |

No se anuncia un catálogo universal de conectores listos para todas las cuentas. Otros proveedores o automatizaciones requieren evaluar el caso. Las marcas corresponden a sus titulares; su mención no implica alianza o certificación.

## Reuniones

Prepará la reunión con proyecto, enlace, mandato y consentimiento. Guardar un borrador no envía automáticamente un asistente.

| Modo | Participación prevista | Control |
| --- | --- | --- |
| Acta | Escucha y notas. | Sin voz. |
| Copiloto | Propone una intervención. | La persona revisa y confirma el texto antes de reproducirlo. |
| Delegado | Participación dentro de un mandato explícito. | Requiere habilitación de voz y límites; no habilita herramientas operativas. |

El resultado puede incluir transcripción, acta con referencias y propuestas de tareas. Registrar una tarea exige confirmación; no ejecuta automáticamente el trabajo propuesto.

La conexión contempla **Google Meet, Microsoft Teams y Zoom**, mediante servicios configurados para la empresa. Se documentó un piloto controlado en Google Meet. Las otras plataformas, la voz real y cada cliente necesitan su propia validación; no se anuncia aceptación general de producción.

La persona responsable debe informar a los participantes y contar con el consentimiento necesario. También deben acordarse proveedores, costos, acceso a medios y retención para cada instalación.

[Ver la pantalla actual](CAPTURAS.md#reuniones) · [Más en la web](https://tinchobot.com/reuniones)

## Dispositivos y wearables

**Implementado en el núcleo:** inventario personal/compartido, QR o enlace temporal, comparación y aprobación de vinculación, proyectos/permisos, suspensión y revocación.

**En desarrollo:** adaptadores físicos ESP32, gafas y Bluetooth; conversación desde wearables, captura de audio/cámara y ejecución de trabajo desde el equipo.

La prueba técnica del permiso no ejecuta conversaciones ni herramientas. Elegir un tipo de equipo en el inventario no demuestra compatibilidad física. No se anuncia integración oficial con fabricantes ni delegación personal operativa en terminales compartidos.

[Ver la pantalla actual](CAPTURAS.md#dispositivos) · [Más en la web](https://tinchobot.com/dispositivos)

## Modelos y plataformas

- **Modelos:** Ollama para modelos locales preparados en el servidor o API propia de OpenAI compatible con el conector. La elección depende del hardware, la tarea y la configuración.
- **Web y web móvil:** acceso a la consola del servidor. Las capturas móviles de este repositorio son del navegador responsive.
- **iPhone:** [disponible en la App Store](https://apps.apple.com/us/app/tinchobot/id6840972791). La demo local simula la experiencia con datos ficticios. El trabajo real requiere una cuenta y un servidor V2 compatible.
- **Android:** instalación directa coordinada; publicación en Google Play pendiente.
- **Desktop/macOS:** el proyecto contempla cliente de escritorio; disponibilidad y distribución deben coordinarse. No hay instalador público en este repositorio.

Un modelo local funciona en el servidor configurado, no necesariamente en el teléfono. Conectores y servicios externos pueden seguir necesitando Internet y generar costos.

[Volver al inicio](../README.md)
