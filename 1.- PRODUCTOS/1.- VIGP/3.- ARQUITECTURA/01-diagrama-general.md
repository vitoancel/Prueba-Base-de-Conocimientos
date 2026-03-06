# 01. Arquitectura General y Paisaje Tecnológico

El ecosistema **VIGP** (Vida Inversión Global Protecta) está diseñado como una arquitectura distribuida que orquestra la venta, emisión y gestión de fondos de inversión.

## Paisaje Arquitectónico Detallado

Este diagrama resume la jerarquía de sistemas, los protocolos de comunicación y el flujo de datos entre la Plataforma Digital, el Core de Seguros y los sistemas corporativos e integraciones de terceros.

```mermaid
graph TB
    subgraph Canales ["Canales de Atención (User Layer)"]
        direction LR
        PD_Front["PD/Ecommerce (Angular)"]
        Net_Priv["Net Privada (React Native)"]
    end

    subgraph Orquestacion ["Capa de Negocio y Orquestación"]
        WSK["WSKuntur (.NET Framework)"]
        VIGP_Back["VIGP Core Backend (.NET)"]
        Tarifario["Tarifario VIGP (Motor Actuarial)"]
        Concilia["Conciliaciones (Tesorería)"]
    end

    subgraph Jobs ["Automatización y Procesamiento Batch"]
        Job_Svc["Cron Jobs (Hangfire)"]
        Integ_Spec["Sincronizador Spectrum (NodeJS)"]
    end

    subgraph Datos ["Capa de Persistencia"]
        DB_Online[("ONLINE DB (Oracle)")]
        DB_VTime[("VTIME (Histórico)")]
        DB_Spec[("BD Intermedia Spectrum (SQL)")]
        DB_VIGP[("BD Intermedia VIGP (SQL)")]
    end

    subgraph Externos ["Sistemas Corporativos e Integraciones"]
        direction TB
        C360["C360 (Clientes/Maestro)"]
        Spec["Spectrum (Inversiones)"]
        Exactus["Exactus (ERP Contable)"]
        
        subgraph MS ["Microservicios Support"]
            PDF["Convert2PDF"]
            LAFT["LAFT / Registro Negativo"]
            IDECON["IDECON (Identidad)"]
            DOCS["Gestor Documental"]
            SES["Amazon SES (Email)"]
        end
    end

    %% --- RELACIONES Y PROTOCOLOS ---

    %% Capa Cliente a Negocio
    PD_Front -->|HTTPS/JSON| WSK
    Net_Priv -->|HTTPS/JSON| VIGP_Back

    %% Flujo de Negocio Interno
    WSK <-->|SQL/OracleClient| DB_Online
    WSK -->|SOAP/WCF| Tarifario
    VIGP_Back -->|SQL| DB_Spec
    Concilia -->|Process| WSK

    %% Integraciones Externas
    WSK -->|REST/WCF| C360
    WSK -->|HTTP/REST| PDF
    WSK -->|HTTP/REST| LAFT
    WSK -->|HTTP/REST| IDECON
    WSK -->|HTTPS| DOCS
    WSK -->|SMTP/API| SES
    
    %% Contabilidad e Inversiones
    DB_Online -->|Bulk Insert / SQL| Exactus
    Integ_Spec -->|SQL Link| Spec
    Integ_Spec -->|ETL| DB_VIGP
    DB_VIGP -->|Sincronización| DB_Spec

    %% Automatización y Emisión
    Job_Svc -->|Exec 1 AM| DB_Online
    Job_Svc -->|Emisión| Core
    DB_Online -->|Validación Cuotas| Job_Svc
    Job_Svc -->|Crea/Suscribe| Spec
    Job_Svc -->|Reporte Excel| SES
    Job_Svc -->|Trigger| PDF
```

## Detalle de Flujos e Integraciones Críticas

| Integración | Descripción Técnica | Nodo Responsable |
| :--- | :--- | :--- |
| **Maestro Clientes (C360)** | Consulta sincronizada de datos personales y estado del cliente mediante WCF/REST. | WSKuntur |
| **Motor Actuarial (Tarifario)** | Obtención de primas técnicas, tasas de mortalidad y parámetros de inversión. | WSKuntur |
| **Gestión de Fondos (Spectrum)** | Sincronización asíncrona del Valor Cuota diario (NAV) para actualización de saldos. | Integ. Spectrum |
| **Generación Documental (PDF)** | Transformación de plantillas HTML a documentos PDF legales (Pólizas, EECC). | Convert2PDF |
| **Mensajería (SES)** | Envío automático de cotizaciones y estados de cuenta (EECC) vía Amazon SES. | WSKuntur / Jobs |
| **Prevención de Fraude (LAFT)** | Validación automática en listas de control y registro negativo durante la cotización. | LAFT / Registro Negativo |
| **Interfaz Contable (Exactus)** | Exportación de asientos contables de recaudación y comisiones al ERP corporativo. | Interfaces Contables |

## Estrategia de Robustez

1. **Resiliencia en Integración**: Uso de *Proxies* y capas de abstracción para proteger el Core ante fallos de C360 o Spectrum.
2. **Alta Disponibilidad de Datos**: Replicación de datos críticos de Spectrum en una base de datos intermedia SQL para consultas de alta velocidad.
3. **Escalabilidad**: Desacoplamiento de procesos pesados (PDF y LAFT) en microservicios independientes.
