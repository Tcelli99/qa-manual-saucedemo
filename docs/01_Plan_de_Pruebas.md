# 01 — Plan de Pruebas (Test Plan)

**Proyecto:** SauceDemo Web E-Commerce (`https://www.saucedemo.com/`)  
**Responsable QA:** Tomás Javier Celli  
**Versión:** 1.0  

---

## 1. Objetivo
Validar la calidad funcional, usabilidad y manejo de errores de los flujos principales de compra en la aplicación web SauceDemo antes de su liberación.

## 2. Alcance

### Dentro del alcance (In Scope)
- **REQ-01 — Autenticación:** Login con credenciales válidas, credenciales inválidas, campos vacíos, usuario bloqueado (`locked_out_user`) y cierre de sesión (logout).
- **REQ-02 — Catálogo de productos:** Visualización de productos, detalle de ítem y ordenamiento (A-Z, Z-A, precio menor a mayor, precio mayor a menor).
- **REQ-03 — Carrito de compras:** Agregar/quitar productos desde catálogo y carrito, actualización del contador (badge) y persistencia durante la sesión.
- **REQ-04 — Proceso de Checkout:** Validación de formulario de datos personales, resumen de compra, cálculo de subtotal/impuesto (8%)/total y confirmación de orden.
- **REQ-05 — Control de acceso y usuarios de prueba:** Comportamiento ante rutas protegidas sin sesión activa y pruebas exploratorias con `problem_user`.

### Fuera del alcance (Out of Scope)
- Pruebas de carga, estrés y rendimiento (Performance Testing).
- Pruebas de seguridad avanzadas (Pentesting / OWASP completo).
- Integración con pasarelas de pago reales (la aplicación simula la confirmación de orden).

## 3. Estrategia y tipos de prueba
- **Smoke Testing:** Validación rápida de login y carga del catálogo.
- **Testing Funcional (Caja Negra):** Ejecución de casos positivos y negativos según criterios de aceptación.
- **Testing de Regresión:** Re-ejecución de flujos críticos tras detectar incidencias.
- **Testing Exploratorio y de Borde:** Casos límite (carrito vacío en checkout, caracteres especiales, comportamiento con `problem_user`).
- **Compatibilidad / Usabilidad:** Validación en escritorio (1920x1080) y viewport móvil (390x844).

## 4. Entorno de pruebas
- **URL:** `https://www.saucedemo.com/`
- **Sistema Operativo:** Windows 11
- **Navegadores:** Google Chrome y Microsoft Edge (versiones estables actuales)
- **Cuentas de prueba:** `standard_user`, `locked_out_user`, `problem_user` (password: `secret_sauce`)

## 5. Criterios de entrada y salida
- **Entrada:** Aplicación accesible, usuarios de prueba activos y requerimientos definidos.
- **Salida:** 100% de los casos de prueba ejecutados, matriz de trazabilidad actualizada y todos los defectos encontrados documentados con severidad y prioridad.

## 6. Riesgos identificados
- Cambios inesperados en el entorno público de SauceDemo.
- Diferencias de comportamiento entre cuentas de prueba diseñadas intencionalmente con defectos (`problem_user`).
