# 02 — Casos de Prueba (Test Cases)

| ID | Req | Módulo | Escenario / Título | Tipo | Pasos resumidos | Resultado esperado | Estado | Bug |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | REQ-01 | Login | Login exitoso con usuario estándar | Smoke / Positivo | 1. Ingresar `standard_user` y `secret_sauce`. 2. Clic en Login. | Redirige a `/inventory.html` y muestra el catálogo. | PASS | — |
| TC-02 | REQ-01 | Login | Login fallido con contraseña incorrecta | Negativo | 1. Ingresar `standard_user` y `wrong_pass`. 2. Clic en Login. | Muestra error: *"Username and password do not match..."*. | PASS | — |
| TC-03 | REQ-01 | Login | Login fallido con campos vacíos | Negativo | 1. Dejar usuario y contraseña vacíos. 2. Clic en Login. | Muestra error: *"Epic sadface: Username is required"*. | PASS | — |
| TC-04 | REQ-01 | Login | Login fallido con usuario bloqueado | Negativo | 1. Ingresar `locked_out_user` y `secret_sauce`. 2. Clic en Login. | Muestra error: *"Sorry, this user has been locked out."* | PASS | — |
| TC-05 | REQ-01 | Login | Cierre de sesión (Logout) | Funcional | 1. Iniciar sesión. 2. Abrir menú lateral. 3. Clic en Logout. | Cierra sesión y redirige a la pantalla de Login. | PASS | — |
| TC-06 | REQ-05 | Seguridad | Acceso directo a `/inventory.html` sin sesión | Negativo | 1. Sin iniciar sesión, navegar a `/inventory.html`. | Bloquea acceso, redirige a Login y muestra mensaje de error. | PASS | — |
| TC-07 | REQ-02 | Catálogo | Ordenar productos por nombre (Z a A) | Funcional | 1. En catálogo, seleccionar filtro `Name (Z to A)`. | Los productos se ordenan alfabéticamente en orden descendente. | PASS | — |
| TC-08 | REQ-02 | Catálogo | Ordenar productos por precio (menor a mayor) | Funcional | 1. En catálogo, seleccionar filtro `Price (low to high)`. | Los productos se ordenan desde `$7.99` hasta `$49.99`. | PASS | — |
| TC-09 | REQ-02 | Catálogo | Visualización de imágenes de productos (`problem_user`) | Funcional | 1. Iniciar sesión con `problem_user`. 2. Revisar catálogo. | Cada producto debe mostrar su imagen correspondiente. | FAIL | BUG-01 |
| TC-10 | REQ-03 | Carrito | Agregar un producto al carrito y validar badge | Smoke / Positivo | 1. Clic en `Add to cart` en *Sauce Labs Backpack*. | El botón cambia a `Remove` y el badge del carrito muestra `1`. | PASS | — |
| TC-11 | REQ-03 | Carrito | Agregar múltiples productos y quitar uno desde el carrito | Funcional | 1. Agregar 2 productos. 2. Ir al carrito. 3. Clic en `Remove` en uno. | Queda 1 producto en el carrito y el badge actualiza a `1`. | PASS | — |
| TC-12 | REQ-03 | Carrito | Quitar producto desde catálogo con `problem_user` | Funcional | 1. Login con `problem_user`. 2. Agregar producto. 3. Clic en `Remove`. | El producto debe quitarse del carrito y el botón volver a `Add to cart`. | FAIL | BUG-02 |
| TC-13 | REQ-03 | Carrito | Persistencia del carrito al recargar página | Regresión | 1. Agregar 1 producto. 2. Presionar F5 (recargar). | El producto permanece en el carrito y el badge mantiene `1`. | PASS | — |
| TC-14 | REQ-04 | Checkout | Flujo de compra completo exitoso (E2E) | Smoke / Positivo | 1. Agregar producto. 2. Ir a Checkout. 3. Completar nombre, apellido y CP. 4. Continue → Finish. | Muestra confirmación *"Thank you for your order!"*. | PASS | — |
| TC-15 | REQ-04 | Checkout | Validación de campos obligatorios vacíos en Checkout | Negativo | 1. Ir a Checkout. 2. Dejar campos vacíos. 3. Clic en `Continue`. | Muestra error: *"Error: First Name is required"*. | PASS | — |
| TC-16 | REQ-04 | Checkout | Cálculo correcto de subtotal, impuesto (8%) y total | Funcional | 1. Agregar Backpack (`$29.99`) y Bike Light (`$9.99`). 2. Avanzar a Checkout Overview. | Item total = `$39.98`, Tax = `$3.20`, Total = `$43.18`. | PASS | — |
| TC-17 | REQ-04 | Checkout | Completar checkout con el carrito vacío | Borde / Negativo | 1. Con 0 productos en carrito, ir al carrito y hacer clic en `Checkout`. 2. Completar datos y confirmar. | El sistema debería impedir iniciar checkout con el carrito vacío. | FAIL | BUG-03 |
| TC-18 | REQ-04 | Checkout | Ingreso de apellido en Checkout con `problem_user` | Funcional | 1. Login con `problem_user`. 2. Agregar producto e ir a Checkout. 3. Escribir en campo *Last Name*. | El campo *Last Name* debe aceptar texto sin sobrescribir *First Name*. | FAIL | BUG-04 |
