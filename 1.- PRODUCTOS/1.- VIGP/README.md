# 📘 Base de Conocimientos - Seguro Vida Inversión Global Protecta (VIGP)

Bienvenido a la base de conocimientos del producto **VIGP**. Este repositorio está organizado para servir tanto a usuarios de negocio/comerciales como a equipos técnicos de desarrollo y arquitectura.

---

## 🗺️ Mapa de Navegación

### 👥 Para Usuarios Finales y Comercial
Contenido enfocado en el "qué", "para qué" y el valor del producto.
* **[1.- PRODUCTO](./1.-%20PRODUCTO/)**: Visión general, beneficios, riesgos y preguntas frecuentes.
* **[2.- PROCESOS](./2.-%20PROCESOS/)**: Flujos operativos (Inversiones, [Emisión y Cotización](./2.-%20PROCESOS/flujo-emision.md)).

### 🛠️ Para Usuarios Técnicos (TI / Devs)
Contenido enfocado en el "cómo", arquitectura, lógica de sistemas y mantenimiento.
* **[3.- ARQUITECTURA](./3.-%20ARQUITECTURA/)**: Diagramas de flujo, [integración de sistemas](./3.-%20ARQUITECTURA/02-integraciones.md) y seguridad.
* **[4.- DESARROLLO](./4.-%20DESARROLLO/)**: 
    * [Decisiones Técnicas (ADRs)](./4.-%20DESARROLLO/2.-%20decisiones-tecnicas/): Registro de decisiones de diseño.
    * [Jobs y Automatización (Hangfire)](./4.-%20DESARROLLO/04-jobs-y-automatizacion.md): Documentación de scripts y procesos programados.
* **[5.- GLOSARIO](./5.-%20GLOSARIO-Y-REFERENCIAS/)**: Definiciones técnicas y de negocio unificadas para evitar ambigüedades.

---

## � Estructura de Directorios (Scaffolding)

```text
/
├── 1.- PRODUCTO (Usuarios Finales/Comercial)
│   ├── 01-overview.md              # Resumen ejecutivo y qué es VIGP
│   ├── 02-manual-usuario.md        # Guía paso a paso para el cliente
│   ├── 03-preguntas-frecuentes.md  # FAQ estructurado
│   └── 04-beneficios-y-riesgos.md  # Detalle de rentabilidad vs riesgos
├── 2.- PROCESOS (Operaciones/Negocio)
│   ├── flujo-emision.md            # Cómo se emite la póliza
│   ├── flujo-siniestros.md         # Proceso en caso de fallecimiento/sepelio
│   └── flujo-inversiones.md        # Cómo se mueve el dinero al fondo
├── 3.- ARQUITECTURA (Técnico)
│   ├── 01-diagrama-general.md      # Diagramas C4 o diagramas de bloques
│   ├── 02-integraciones.md         # Mapeo de sistemas externos
│   └── 03-seguridad.md             # Autenticación y cifrado
├── 4.- DESARROLLO (Técnico/Devs)
│   ├── 01-dependencias.md          # Librerías y servicios de terceros
│   ├── 02-decisiones-tecnicas/     # ADR (Architectural Decision Records)
│   │   ├── ADR-001-uso-de-mermaid.md
│   │   └── ADR-002-calculo-rentabilidad.md
│   ├── 03-formato-datos.md         # Estructura de JSONs/Tablas de BD
│   └── 04-jobs-y-automatizacion.md  # Scripts recurrentes (ej: cobro mensual)
└── 5.- GLOSARIO-Y-REFERENCIAS
    └── index.md                    # Diccionario unificado
```

---

## �🚀 Cómo empezar
1. Si eres nuevo en el producto, empieza por el **[Overview del Producto](./1.-%20PRODUCTO/01-overview.md)**.
2. Si vas a implementar un cambio o corrección técnica, revisa la **[Arquitectura General](./3.-%20ARQUITECTURA/01-diagrama-general.md)** y los **[ADRs](./4.-%20DESARROLLO/2.-%20decisiones-tecnicas/ADR-002-calculo-rentabilidad.md)** vigentes.

## 📌 Notas
- Toda la documentación técnica que incluya lógica de negocio debe referenciar el archivo original de la **[Base de Conocimiento General](./1.-%20BASE%20DE%20CONOCIMIENTO/GENERAL.md)** para asegurar la consistencia.
- Se recomienda el uso de **Mermaid.js** para el mantenimiento de diagramas técnicos.
