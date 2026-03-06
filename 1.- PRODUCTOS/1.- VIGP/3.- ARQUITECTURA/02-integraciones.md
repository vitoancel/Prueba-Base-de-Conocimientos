# 02. Mapeo de Integraciones y Flujos de Datos

El sistema VIGP depende de una red de integraciones críticas para asegurar la consistencia del cliente y la rentabilidad de sus fondos.

## Matriz de Integración

Este diagrama de red detalla los puntos de contacto técnicos entre la Plataforma Digital y el ecosistema corporativo.

```mermaid
graph LR
    VIGP[("VIGP Ecosistema")] --- C360["C360 (Clientes)"]
    VIGP --- SPEC["Spectrum (Carteras)"]
    VIGP --- EXA["Exactus (ERP)"]
    VIGP --- MS["Microservicios support"]

    subgraph "Flujos de Datos"
        direction TB
        f1["C360: SOAP/REST<br/>(Datos Personales)"]
        f2["Spectrum: SQL Link/WebAPI<br/>(Valor Cuota / Movimientos)"]
        f3["Exactus: Txt/SQL<br/>(Asientos Contables)"]
        f4["MS: REST/HTTPS<br/>(Docs, PDF, LAFT)"]
    end

    C360 --- f1
    SPEC --- f2
    EXA --- f3
    MS --- f4
```

## Detalle de Integraciones Críticas

| Origen | Destino | Protocolo | Descripción |
| :--- | :--- | :--- | :--- |
| **WSKuntur** | **C360** | REST/WCF | Validación de identidad y recuperación de datos maestros. |
| **VIGP Jobs** | **Spectrum** | REST/API | Sincronización inicial de cliente y suscripción de cuotas (1 AM). |
| **VIGP Jobs** | **Operaciones** | Email/Excel | Notificación de resultados de emisión y validación de cuotas. |
| **Interfaces Contables** | **Exactus** | Archivo/SQL | Envío masivo de asientos generados de primas y recaudación. |
| **WSKuntur** | **Convert2PDF** | REST | Generación asíncrona de la carátula de póliza y condiciones. |
| **LAFT Backend** | **Listas Negras** | REST | Verificación preventiva de lavado de activos durante la evaluación. |

## Puntos de Falla Críticos

- **Conectividad con C360**: Un downtime en este servicio impide el registro de nuevos prospectos.
- **Sincronización Spectrum**: Si el valor cuota no se carga, no se pueden procesar los retiros parciales ni el cierre mensual.
