# Portal Legal MAOSA

> Caso de estudio — portal web interno del departamento Legal de **MAOSA** (Manuel Arroyo Ortega y Sucesores, S.A. de C.V.), Distribuidor Asociado de Pemex con sede en Morelia, Michoacán.
> El código es privado y propiedad de la empresa; este repositorio documenta el problema, la arquitectura, las decisiones y los resultados.

🇺🇸 [Read in English](README.md)

**Mi rol:** Desarrollo Web y Digitalización, área Comercial — diseño y desarrollo del módulo de punta a punta (modelo de datos, API REST, frontend, integraciones, migraciones y publicaciones).  
**Periodo:** septiembre 2026 – a la fecha · **Estado:** en producción — uso diario de Legal y Finanzas, y uso semanal de los gerentes de estación.

---

## El problema

El departamento Legal llevaba juicios, contratos, actividades diarias y la cartera de las estaciones de servicio en archivos de Excel separados. La información se duplicaba, no había historial de cambios, los gerentes no podían ver sus propios datos y los reportes mensuales se armaban a mano.

## La solución

Un módulo dentro de la plataforma interna de MAOSA que concentra el trabajo de Legal en un solo lugar, con permisos según el rol de cada usuario:

| Área | Qué hace |
|---|---|
| **Centro de comando** | Indicadores por periodo (mes, año, rango libre), gráfica de actividades, alertas y carga de trabajo por abogado |
| **Reporte mensual** | Corte mensual con comparativa contra el mes anterior y tendencia anual, calculado al momento (sin fotos que mantener) |
| **Juicios, Actividades, Contratos** | Altas, consultas, cambios y bajas lógicas con filtros e historial de auditoría automático |
| **Integración con Intelisis CRM** | Vista de solo lectura de las oportunidades de venta de Intelisis CRM y de las acciones pendientes de Legal, actualizada a petición; marca las oportunidades "listas para Legal" |
| **Carteras por estación** | Cada gerente ve y actualiza solo su cartera; Legal y Finanzas ven todas. Carga de estados de cuenta (Excel/PDF), plantilla descargable, cuentas de crédito y contado, promesas de pago y seguimiento |
| **Sincronización con GasLight** | Saldos y adeudos importados de GasLight (sistema administrativo de las estaciones), con indicador de cuadre y comparativa antes/después entre cortes |
| **Avisos a estaciones** | Legal envía notas, avisos o instrucciones a una o varias estaciones; el gerente da "Enterado" y responde; Legal recibe alerta de la respuesta |
| **Bitácora** | Accesos, pantallas visitadas y exportaciones de becarios, auxiliares y gerentes |
| **Generador de contratos** | Arma documentos de contrato a partir de plantillas |
| **Padrón regulatorio** | Contratos de suministro bajo el permiso de comercialización de la empresa (proveedores, clientes y destinos) |
| **Campana de alertas** | Registros nuevos, cambios de estado, comentarios y fechas próximas o vencidas |

## Arquitectura

```mermaid
flowchart LR
    U[Navegador] -->|cookie de sesión| S[Shell de la plataforma<br/>BFF / proxy reverso<br/>login Auth0]
    S -->|/legal| W[legal-web<br/>SPA React en nginx]
    S -->|/api/legal<br/>token Bearer + X-User-Grants| A[legal-api<br/>FastAPI]
    A --> DB[(Cloud SQL<br/>PostgreSQL<br/>esquema legal)]
    A -->|actualización a petición| CRM[API de Intelisis CRM]
    A -->|importación de archivos| GL[Reportes de GasLight<br/>de las estaciones]
```

- **Micro-frontends hub & spoke:** el Shell de la empresa maneja el inicio de sesión y hace de proxy para cada módulo. El módulo nunca ve el token; el backend es privado (solo tráfico interno).
- **Control de acceso por atributos:** los permisos llegan como grants (`modulo:submodulo:accion`) y se validan en cada endpoint; el frontend solo oculta lo que el usuario no puede usar.
- **Publicaciones:** builds disparados por etiquetas en Google Cloud Build que despliegan a Cloud Run (primero backend, luego frontend).

## Tecnologías

- **Backend:** Python, FastAPI, SQLAlchemy 2, Pydantic, PostgreSQL, openpyxl, pdfplumber
- **Frontend:** React 19, TypeScript (estricto), Vite, Tailwind CSS 4, React Router 7, lucide-react
- **Nube:** Google Cloud Run, Cloud SQL, Cloud Build, Secret Manager, Auth0
- **Prácticas:** migraciones SQL versionadas, auditoría en cada tabla, flujo Git con etiquetas de publicación
- **Desarrollo asistido por IA:** Claude Code (Anthropic) para implementación, refactorización y revisión de código; cada cambio lo reviso y pruebo en local antes de publicarlo

## Decisiones clave

- **Filtros por rango de fechas en vivo en lugar de fotos mensuales.** Si se corrige un dato viejo, el reporte de ese mes se actualiza solo; no hay cierre de mes que correr ni arreglar.
- **Integraciones a petición, no en segundo plano.** Los datos de Intelisis CRM y de GasLight se actualizan cuando el usuario presiona un botón. Nada consulta solo, y eso mantiene bajos los costos de Cloud Run y de la base.
- **Consultas ligeras desde el diseño.** Rangos de fechas y límites en todo; el histórico anual sale en 3 consultas en vez de una por mes y las alertas en una sola consulta.
- **Acceso por renglón para gerentes.** Una tabla liga a cada gerente con su estación y la API filtra con ella: un gerente nunca puede leer otra estación, ni siquiera llamando a la API directamente.
- **Revisión de accesibilidad.** Ventanas usables con teclado, manejo de foco, avisos legibles, buen contraste y diseño responsivo en todas las pantallas.

## Retos resueltos

- Importar estados de cuenta en Excel y PDF de 7 estaciones, cada uno con su formato, a un mismo modelo, con una plantilla para estandarizar las cargas futuras.
- Cuadrar los datos del portal con GasLight: mismo signo que la fuente, y los clientes que faltan en un reporte se mantienen visibles y marcados en lugar de borrarse.
- Diferencias de nombre de permisos entre la plataforma y el módulo (`-` contra `_`): se diagnosticaron con una vista de permisos en pantalla y se corrigieron sin afectar a los usuarios existentes.
- Migración de datos históricos desde los Excel anteriores.

## Resultados

- Legal, Finanzas y los gerentes de estación trabajan con una sola fuente de verdad en lugar de hojas de cálculo separadas.
- Los gerentes actualizan su propia cartera y Legal sigue la actividad de cada estación sin pedir archivos.
- El reporte mensual pasó de manual a automático.
- Más de 60 versiones publicadas (backend + frontend) y 19 migraciones de base de datos, sin cambios aplicados fuera del control de versiones.

## Capturas

_Próximamente — tomadas de un entorno local con datos de prueba o con montos y nombres difuminados._

---

*Construido sobre la plataforma compartida de micro-frontends de MAOSA (el Shell, la librería de autenticación y las plantillas de CI/CD las mantiene el equipo de plataforma). Publicado con autorización de la empresa. No incluye código fuente, credenciales ni datos del negocio.*
