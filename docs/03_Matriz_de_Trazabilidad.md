# 03 — Matriz de Trazabilidad (RTM)

Mapeo entre los requerimientos funcionales del sistema, los casos de prueba diseñados y las incidencias detectadas durante la ejecución.

| ID Req | Descripción del Requerimiento | Casos de Prueba Asociados | Aprobados | Fallidos | Bugs Asociados | Cobertura |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| **REQ-01** | Gestión de autenticación (login válido, errores, usuario bloqueado y logout) | TC-01, TC-02, TC-03, TC-04, TC-05 | 5 | 0 | — | 100% |
| **REQ-02** | Visualización y ordenamiento del catálogo de productos | TC-07, TC-08, TC-09 | 2 | 1 | BUG-01 | 100% |
| **REQ-03** | Gestión del carrito de compras y persistencia en sesión | TC-10, TC-11, TC-12, TC-13 | 3 | 1 | BUG-02 | 100% |
| **REQ-04** | Proceso de checkout, validaciones de formulario y cálculo de totales | TC-14, TC-15, TC-16, TC-17, TC-18 | 3 | 2 | BUG-03, BUG-04 | 100% |
| **REQ-05** | Control de acceso a rutas privadas sin sesión iniciada | TC-06 | 1 | 0 | — | 100% |
| **TOTAL** | **5 Requerimientos** | **18 Casos de Prueba** | **14** | **4** | **4 Bugs** | **100%** |
