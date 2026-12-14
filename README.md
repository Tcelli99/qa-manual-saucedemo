# QA Manual Testing Portfolio — SauceDemo (E-Commerce Web)

Proyecto práctico de **QA / QC Manual** ejecutado sobre la aplicación web de e-commerce [SauceDemo](https://www.saucedemo.com/), aplicando el ciclo de vida de testing (**STLC**): análisis de requerimientos, planificación, diseño y ejecución de casos de prueba, matriz de trazabilidad, reporte de incidencias estilo Jira y uso de **IA generativa** para derivación de escenarios de borde.

## Objetivo

Demostrar de forma práctica y documentada el proceso completo de aseguramiento de calidad manual sobre los flujos críticos de un e-commerce:
- Autenticación de usuarios y manejo de errores.
- Navegación, visualización y ordenamiento del catálogo de productos.
- Gestión del carrito de compras.
- Proceso de checkout y validación de totales.

## Estructura del repositorio

| Archivo | Descripción |
| :--- | :--- |
| [docs/01_Plan_de_Pruebas.md](docs/01_Plan_de_Pruebas.md) | Alcance, estrategia de testing, entornos, criterios de entrada/salida y riesgos. |
| [docs/02_Casos_de_Prueba.md](docs/02_Casos_de_Prueba.md) | 18 casos de prueba funcionales, negativos y de borde con pasos y resultados esperados. |
| [docs/02_Casos_de_Prueba.csv](docs/02_Casos_de_Prueba.csv) | Misma suite en formato CSV listo para importar en Excel, Google Sheets o Jira/Zephyr. |
| [docs/03_Matriz_de_Trazabilidad.md](docs/03_Matriz_de_Trazabilidad.md) | Mapeo completo entre Requerimientos (`REQ`), Casos de Prueba (`TC`) y Bugs (`BUG`). |
| [docs/04_Reporte_de_Bugs.md](docs/04_Reporte_de_Bugs.md) | Reporte detallado de 4 incidencias encontradas con formato estándar de Jira. |
| [docs/05_IA_Aplicada_a_QA.md](docs/05_IA_Aplicada_a_QA.md) | Prompts y flujo de trabajo con ChatGPT/Claude para derivar casos de borde y estandarizar reportes. |

## Resumen de ejecución

- **Entorno:** Windows 11 · Google Chrome (última versión) · Resolución 1920x1080 y vista móvil (DevTools 390x844).
- **Casos ejecutados:** 18
- **Aprobados (Pass):** 14
- **Fallidos (Fail):** 4 *(documentados en `04_Reporte_de_Bugs.md`)*
- **Cobertura de requerimientos:** 100% (`REQ-01` a `REQ-05`)

## Herramientas y metodología

- **Metodología:** STLC · Testing funcional, de regresión, humo (smoke), caja negra y exploratorio.
- **Gestión y documentación:** Estándar Jira (severidad, prioridad, pasos de reproducción), Markdown y CSV.
- **IA aplicada a QA:** Prompt engineering con ChatGPT y Claude para revisión de cobertura y casos de borde.

## Autor

**Tomás Javier Celli** — QA Manual · Estudiante de Ingeniería en Informática (UADE)
- LinkedIn: [linkedin.com/in/tomas-celli](https://www.linkedin.com/in/tomas-celli/)
- Email: `tomascelli199@gmail.com`
