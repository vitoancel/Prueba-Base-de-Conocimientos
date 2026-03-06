# 04. Jobs y Automatización

VIGP utiliza procesos programados para mantener la integridad de los saldos y cumplir con los cierres mensuales.

## VIGP Cron Jobs (Hangfire)

El sistema utiliza **Hangfire** como orquestador de tareas en segundo plano.

### Tareas Principales

| Job Name | Frecuencia | Descripción |
| :--- | :--- | :--- |
| **Sincronización Spectrum** | Diaria | Obtiene el valor cuota actualizado de los fondos de inversión. |
| **Descuento de Costos** | Mensual | Aplica la fórmula de descuento (Gastos Admin, Fix, Var) al saldo del cliente. |
| **Emisión de EECC** | Mensual | Genera y envía por mail los Estados de Cuenta electrónicos. |
| **Interfaces Contables** | Diaria/Cierre | Genera los archivos o servicios para el registro en **Exactus**. |

## Monitoreo

El dashboard de Hangfire permite:
- Re-ejecutar jobs fallidos.
- Ver logs de procesamiento en tiempo real.
- Ajustar las ventanas de mantenimiento.

---
Lógica de cálculo detallada en [ADR-002: Cálculo de Rentabilidad](../4.-%20DESARROLLO/2.-%20decisiones-tecnicas/ADR-002-calculo-rentabilidad.md).
