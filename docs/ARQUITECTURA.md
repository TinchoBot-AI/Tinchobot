# Arquitectura conceptual de V2

Esta es una explicación pública del producto. No contiene código, instrucciones de despliegue ni detalles de una instalación particular.

```mermaid
flowchart LR
    U[Personas: web y clientes] --> T[Tincho: conversación y pedidos]
    T --> P[Empresa, proyectos y permisos]
    P --> C[Contexto y fuentes autorizadas]
    T --> E[Especialistas según el caso]
    T --> M[Modelo local o API propia]
    E --> R[Resultado y evidencia]
    T --> R
    R --> H[Revisión humana]
    H --> S[Seguimiento del pedido]
```

## Contexto por empresa y proyecto

La conversación y el pedido se relacionan con un ámbito concreto. Las fuentes disponibles se seleccionan según ese ámbito y sus permisos. Un documento o un mensaje recibido aporta información, no autorización para ejecutar acciones.

## Un equipo IA con alcance

Tincho ordena el pedido y orienta el siguiente paso. Análisis, Sistemas y Calidad aportan cuando corresponde. La presencia de un rol no habilita acceso general a infraestructura, código o comunicaciones.

## Modelos y conexiones son cosas diferentes

El modelo interpreta y prepara respuestas. Las conexiones delimitan qué fuentes y herramientas están disponibles. Elegir un proveedor de IA no habilita automáticamente todas las conexiones ni sus operaciones.

Un modelo local corre en el servidor configurado. Una API propia usa la cuenta del proveedor correspondiente. Los costos y capacidades dependen de esa elección y de los servicios conectados.

## Reuniones

Tienen preparación, consentimiento y configuración propios. El asistente participa según el modo habilitado y produce resultados revisables. Un acta o propuesta de tarea no autoriza cambios de sistemas o envíos.

## Dispositivos

El núcleo administra inventario, vinculación y alcance de acceso. Los adaptadores físicos se desarrollan por separado. Una comprobación técnica de permisos no ejecuta por sí misma trabajo empresarial.

## Revisión y trazabilidad

El pedido conserva preguntas, avances, decisiones y evidencia. Si una operación tiene un resultado incierto, se concilia antes de repetirla. El cierre depende de revisar el resultado dentro del alcance acordado.

[Funcionalidades y límites](FUNCIONALIDADES.md) · [Volver al inicio](../README.md)
