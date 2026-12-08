# PayOn Shopify

**PayOn — Paga y activa.**

PayOn es una infraestructura modular que conecta pagos digitales CoDi mediante Pey con la activación de máquinas automáticas y servicios físicos. Este repositorio es el entregable independiente de PayOn para la integración con Shopify en el Shopify Bounty de Hackatón México 2026.

## Objetivo

Explorar una integración autónoma con Shopify para administrar productos y órdenes, recibir eventos de la plataforma y, si las autorizaciones y condiciones del bounty lo permiten, coordinar cobros CoDi autorizados y el cumplimiento de pedidos mediante dispositivos automáticos.

## Problema y propuesta de valor

Los pagos digitales y la entrega de productos o servicios físicos suelen operar como procesos separados. PayOn propone una capa modular para vincular una confirmación de pago válida con la gestión de una orden y, cuando corresponda, con la activación de un dispositivo físico. La integración busca ofrecer a comercios y clientes una experiencia de pago y cumplimiento coordinada, sin asumir que Shopify ha autorizado un método de pago específico.

## Arquitectura preliminar

La arquitectura está sujeta a validación técnica, requisitos del bounty y autorizaciones de Shopify y Pey. El flujo de pago representado es conceptual y no implica que la integración esté aprobada.

```mermaid
flowchart LR
    buyer[Cliente] --> storefront[Storefront y checkout oficial de Shopify]
    merchant[Comercio] --> app[Aplicación PayOn para Shopify]
    app <--> admin[Shopify Admin GraphQL API]
    shopify[Shopify Webhooks] --> gateway[Amazon API Gateway]
    gateway --> handlers[AWS Lambda<br/>handlers Python]
    handlers --> shopifyIntegration[Integración Shopify]
    shopifyIntegration <--> admin
    handlers --> orders[(Amazon DynamoDB<br/>órdenes y estado)]
    handlers --> secrets[AWS Secrets Manager]
    handlers -. "solo con autorización aplicable" .-> pey[Integración Pey / CoDi]
    handlers -. "opcional; sujeto a validación" .-> devices[Dispositivos automáticos<br/>y servicios físicos]
    cdk[AWS CDK<br/>TypeScript] -. define .-> gateway
    cdk -. define .-> handlers
    cdk -. define .-> orders
```

Los componentes de backend previstos validarán los webhooks de Shopify y gestionarán de forma segura los secretos. Los detalles de autenticación, persistencia, pagos y cumplimiento se definirán antes de implementar flujos funcionales.

## Stack tecnológico

- **Aplicación Shopify:** React Router y TypeScript.
- **Administración de Shopify:** Shopify Admin GraphQL API y Shopify Webhooks.
- **Pagos:** API de Pey y CoDi, únicamente mediante un flujo permitido y autorizado.
- **Backend:** Python en AWS Lambda, expuesto mediante Amazon API Gateway.
- **Persistencia y secretos:** Amazon DynamoDB y AWS Secrets Manager.
- **Infraestructura:** AWS CDK con TypeScript.

## Estructura del repositorio

| Directorio | Responsabilidad prevista |
| --- | --- |
| `shopify-app/app/` | Aplicación Shopify con React Router y TypeScript. |
| `shopify-app/extensions/` | Extensiones de Shopify, si el alcance aprobado las requiere. |
| `shopify-app/public/` | Recursos públicos de la aplicación. |
| `backend/domain/` | Modelos y reglas de dominio independientes de proveedores. |
| `backend/handlers/` | Puntos de entrada de AWS Lambda. |
| `backend/integrations/pey/` | Adaptadores previstos para Pey y CoDi. |
| `backend/integrations/shopify/` | Adaptadores previstos para APIs y eventos de Shopify. |
| `backend/security/` | Validación de solicitudes, webhooks y manejo de seguridad. |
| `infrastructure/cdk/` | Definiciones de infraestructura con AWS CDK y TypeScript. |
| `contracts/` | Contratos y esquemas compartidos entre componentes. |
| `tests/` | Pruebas que se incorporarán con la implementación. |
| `scripts/` | Herramientas de desarrollo y mantenimiento, si son necesarias. |
| `docs/` | Decisiones de arquitectura y documentación complementaria. |

## Funcionalidades previstas

- Consultar y administrar productos mediante Shopify Admin GraphQL API.
- Recibir eventos de órdenes mediante webhooks y validar su autenticidad.
- Mantener el estado de procesamiento de órdenes de forma segura e idempotente.
- Evaluar un flujo de pago CoDi mediante Pey sujeto a aprobación y a los requisitos definitivos del bounty.
- Explorar el cumplimiento de órdenes por dispositivos automáticos cuando sea aplicable.

Estas funcionalidades son objetivos de diseño; todavía no están implementadas.

## Independencia respecto a PayOn Core

Este repositorio es un entregable autónomo: tendrá sus propios contratos, backend e infraestructura, y no dependerá directamente del código fuente de `payon-core`. Las integraciones con Shopify y Pey se definirán mediante adaptadores para mantener los componentes desacoplados.

## Restricciones de Shopify y pagos

- Se utilizará el checkout oficial de Shopify; no se implementarán mecanismos para evadirlo o sustituirlo por un flujo no autorizado.
- No se afirma que Shopify haya aprobado la integración de Pey o CoDi como método de pago.
- Cualquier cobro dependerá de la autorización expresa de Shopify, de la elegibilidad de la integración y de las reglas definitivas del Shopify Bounty.
- La gestión de órdenes, pagos y cumplimiento se habilitará solo dentro de los permisos y políticas aplicables de Shopify.
- Las credenciales y secretos no se incluirán en el repositorio; su gestión en AWS Secrets Manager es una propuesta de arquitectura, no una configuración existente.

## Estado inicial

El repositorio contiene únicamente la estructura documental inicial. No incluye código funcional, dependencias instaladas, una aplicación remota de Shopify, credenciales, configuración de CI/CD ni infraestructura desplegada. La integración de pagos y el alcance definitivo están pendientes de validación y autorización.
