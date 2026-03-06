# ADR-002: Cálculo de Rentabilidad Neta

## Contexto
El cálculo de rentabilidad para el producto VIGP debe ser preciso y auditable, ya que afecta directamente al capital del cliente.

## Decisión
Se implementará un proceso mensual que:
1. Obtenga el valor de cuota del fondo al cierre de mes.
2. Calcule la variación porcentual (Rentabilidad Bruta).
3. Aplique el descuento de Gastos Fijos, Gastos Variables y Comisiones.
4. Actualice el saldo del Fondo Acumulado.

## Consecuencias
- **Positivas**: Claridad total para el cliente en su estado de cuenta.
- **Negativas**: Mayor carga de procesamiento en fechas de cierre mensual.

---
Referencia de costos: [GENERAL.md](file:///c:/Users/vlezama/Desktop/IA/VIGP%20BASE%20DE%20CONOCIMIENTOS/1.-%20BASE%20DE%20CONOCIMIENTO/GENERAL.md#L36-L44)
