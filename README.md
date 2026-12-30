<p align="center"><img src="assets/logo.svg" alt="TinchoBot" width="300"></p>

# TinchoBot V2

**Tu empresa en contexto. Tu equipo de IA, trabajando.**

Acercamos la inteligencia artificial al trabajo diario de las pymes, especialmente a los equipos que tienen poca experiencia técnica, tiempo limitado y presupuestos ajustados.

Con TinchoBot podés conversar, conectar información de tu empresa, preparar pedidos y seguir el trabajo desde una misma consola. Empezamos por un proceso concreto, con implementación acompañada, permisos claros y revisión humana.

[Conocé el producto](https://tinchobot.com) · [Coordinar una demo](mailto:martin@thxu.eu?subject=TinchoBot%20para%20mi%20empresa) · [LinkedIn](https://www.linkedin.com/company/tinchobot/) · [Compartir un caso de uso](https://github.com/TinchoBot-AI/Tinchobot/issues/new?template=caso-de-uso.md)

> **Este repositorio contiene la presentación y documentación pública de V2. El código de la aplicación todavía no está publicado.** La apertura open source está en preparación: aún no hay distribución instalable, descarga del motor ni licencia de software anunciada. [Estado y límites](docs/ESTADO.md).

## Probá una tarea de tu pyme

**[Probá los tres ejercicios en la web](https://tinchobot.com/ia-para-pymes?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea)** · [Descargá la guía en PDF](https://github.com/TinchoBot-AI/Tinchobot/raw/main/docs/ia-para-pymes.pdf) · [Mirá las demos de 52 segundos](https://tinchobot.com/?utm_source=github&utm_medium=referral&utm_campaign=primera_tarea#videos)

Podés empezar sin instalar TinchoBot. Usá los datos ficticios en un chat de IA que ya tengas o resolvé el caso a mano y compará el resultado.

| Si hoy necesitás… | Empezá por… |
| --- | --- |
| Saber qué presupuestos siguen abiertos | [Ventas](docs/IA_PARA_PYMES.md#ventas) |
| Recuperar las tareas y fechas de una reunión | [Reuniones](docs/IA_PARA_PYMES.md#reuniones) |
| Detectar precios que no coinciden antes de cotizar | [Compras](docs/IA_PARA_PYMES.md#compras) |

**¿Coordinás una capacitación?** [Descargá la ficha del taller de 25 minutos](https://github.com/TinchoBot-AI/Tinchobot/raw/main/docs/taller-ia-para-pymes.pdf). Compará dos listas de precios con tu equipo y decidí qué habría que verificar antes de enviar un presupuesto. Incluye datos ficticios, una consigna y un QR para practicar.

¿Tenés iPhone? [Explorá la demo de TinchoBot en la App Store](https://apps.apple.com/us/app/tinchobot/id6840972791). Usa datos ficticios y simula el recorrido sin registro. Para trabajar con datos reales necesitás una cuenta y un servidor V2 configurado.

[Estimá costos orientativos para tu pyme](https://tinchobot.com/pymes#costos-pymes) · [Mirá la serie completa en YouTube](https://www.youtube.com/playlist?list=PLKKRnPqLs7yQ) · [Instagram](https://www.instagram.com/tinchobot_com/)

![Equipo IA de TinchoBot V2, con datos de demostración](assets/v2-equipo-desktop.jpg)

*Captura real de V2 con datos de demostración. Las pantallas muestran el producto en desarrollo; este repositorio no permite instalarlo todavía.*

## ¿Para qué sirve?

| Necesidad de tu equipo | Cómo ayuda TinchoBot V2 |
| --- | --- |
| Encontrar información de la empresa | Consultas con contexto por proyecto y fuentes que podés revisar. |
| Convertir una idea en trabajo concreto | Preparación del pedido, alcance, criterios de revisión y seguimiento. |
| Ordenar documentos y resultados | Información autorizada, informes y entregas dentro de un mismo contexto. |
| Dar seguimiento a lo conversado en una reunión | Preparación, actas, transcripción y propuestas de tareas para revisar. |
| Trabajar desde distintos equipos | Consola web y acceso móvil; disponibilidad de apps según plataforma. |
| Administrar dispositivos | Inventario, vinculación temporal y permisos; conectores físicos en desarrollo. |

La disponibilidad depende de la instalación, las conexiones y los permisos configurados. No todos los pedidos habilitan ejecución automática. [Matriz de funcionalidades y límites](docs/FUNCIONALIDADES.md).

## Un primer proceso, paso a paso

1. Elegí un problema concreto y una persona responsable.
2. Prepará el proyecto, su información y los permisos necesarios.
3. Configurá el modelo de IA: local con Ollama o una API propia compatible.
4. Empezá con una consulta y un pedido pequeño con criterios claros.
5. Revisá las fuentes, el resultado y la evidencia antes de darlo por terminado.

La consola incluye **Primeros pasos** y un manual integrado. [Guía pública para empezar](docs/PRIMEROS_PASOS.md).

## Reuniones y dispositivos

### Tus reuniones, conectadas al trabajo

Prepará la participación de Tincho con alcance y consentimiento. Los modos **Acta**, **Copiloto** y **Delegado** tienen distintos límites de participación y voz. La integración contempla Google Meet, Microsoft Teams y Zoom; el alcance de las pruebas reales y de la voz sigue siendo específico de cada plataforma e instalación.

![Preparación de una reunión en V2, con un borrador de demostración](assets/v2-reuniones-desktop.jpg)

*Borrador de demostración; no representa una reunión real completada. Las propuestas de tareas requieren revisión y no disparan acciones operativas automáticamente.*

[Reuniones: funcionamiento y estado](docs/FUNCIONALIDADES.md#reuniones) · [Ver en la web](https://tinchobot.com/reuniones)

### Dispositivos y wearables

El núcleo permite registrar equipos personales o compartidos, vincularlos mediante QR o enlace temporal y administrar su acceso. Los adaptadores físicos para ESP32, gafas y Bluetooth, así como la conversación o captura de audio/cámara desde esos equipos, siguen en desarrollo.

![Inventario de dispositivos de demostración en V2](assets/v2-dispositivos-desktop.jpg)

*Los tipos de equipo identifican dispositivos previstos; no acreditan compatibilidad física ni integración oficial con fabricantes.*

[Dispositivos: alcance actual](docs/FUNCIONALIDADES.md#dispositivos-y-wearables) · [Ver en la web](https://tinchobot.com/dispositivos)

## Una apuesta por el open source

La dirección del proyecto es abrir TinchoBot y construir una comunidad alrededor de su uso y mejora. La propuesta de sostenibilidad está en la **implementación, la formación y el soporte**.

La publicación del código se preparará con una licencia explícita, revisión de dependencias, ejemplos sin datos privados y documentación reproducible. No anunciamos una fecha ni una descarga instalable antes de completar esos pasos. [Roadmap público](docs/ROADMAP.md).

## Explorar y participar

- [Estado de V2 y de la publicación](docs/ESTADO.md)
- [Funcionalidades, conexiones y plataformas](docs/FUNCIONALIDADES.md)
- [Primeros pasos para una pyme](docs/PRIMEROS_PASOS.md)
- [Arquitectura conceptual y control](docs/ARQUITECTURA.md)
- [Galería de capturas actuales](docs/CAPTURAS.md)
- [Preguntas frecuentes](docs/PREGUNTAS_FRECUENTES.md)
- [Cómo participar ahora](CONTRIBUTING.md)

Creado por [Martín Escudero](https://github.com/mescu74). Recursos actualizados el 31 de diciembre de 2026.
