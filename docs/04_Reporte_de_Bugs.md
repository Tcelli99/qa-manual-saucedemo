# 04 — Reporte de Incidencias (Bug Reports)

Formato estandarizado estilo **Jira** para reporte y seguimiento de defectos.

---

## BUG-01 — Todas las imágenes del catálogo muestran el mismo recurso incorrecto para `problem_user`
- **Severidad:** Media (Funcional / UI)
- **Prioridad:** Media
- **Módulo:** Catálogo (`/inventory.html`)
- **Caso de prueba relacionado:** `TC-09`
- **Entorno:** Windows 11 · Chrome · `https://www.saucedemo.com/`
- **Pasos para reproducir:**
  1. Navegar a `https://www.saucedemo.com/`.
  2. Iniciar sesión con usuario `problem_user` y contraseña `secret_sauce`.
  3. Observar las miniaturas de todos los productos en el catálogo.
- **Resultado actual:** Todos los productos muestran la misma imagen incorrecta (`sl-404.jpg`).
- **Resultado esperado:** Cada producto debe mostrar su imagen real asociada.

---

## BUG-02 — El botón "Remove" en el catálogo no quita productos del carrito para `problem_user`
- **Severidad:** Alta (Bloquea modificación del carrito desde el catálogo)
- **Prioridad:** Alta
- **Módulo:** Catálogo / Carrito
- **Caso de prueba relacionado:** `TC-12`
- **Entorno:** Windows 11 · Chrome
- **Pasos para reproducir:**
  1. Iniciar sesión con `problem_user`.
  2. Hacer clic en `Add to cart` en *Sauce Labs Backpack*.
  3. Hacer clic en `Remove` sobre el mismo producto.
- **Resultado actual:** El botón permanece en estado `Remove` y el contador del carrito sigue en `1`.
- **Resultado esperado:** El producto debe eliminarse del carrito, actualizar el contador y restablecer el botón a `Add to cart`.

---

## BUG-03 — El sistema permite completar un checkout exitoso con el carrito vacío
- **Severidad:** Alta (Regla de negocio crítica)
- **Prioridad:** Alta
- **Módulo:** Carrito / Checkout (`/cart.html` → `/checkout-step-one.html`)
- **Caso de prueba relacionado:** `TC-17`
- **Entorno:** Windows 11 · Chrome · `standard_user`
- **Pasos para reproducir:**
  1. Iniciar sesión con `standard_user` sin agregar productos al carrito.
  2. Hacer clic en el ícono del carrito.
  3. Hacer clic en el botón `Checkout`.
  4. Completar *First Name*, *Last Name* y *Postal Code*, hacer clic en `Continue` y luego en `Finish`.
- **Resultado actual:** El sistema permite avanzar y muestra *"Thank you for your order!"* con total `$0.00` y 0 ítems.
- **Resultado esperado:** El botón `Checkout` debe estar deshabilitado o mostrar un mensaje indicando que el carrito está vacío.

---

## BUG-04 — El campo "Last Name" en Checkout sobrescribe "First Name" y bloquea la compra para `problem_user`
- **Severidad:** Crítica (Bloquea el flujo principal de compra)
- **Prioridad:** Crítica
- **Módulo:** Checkout Step One (`/checkout-step-one.html`)
- **Caso de prueba relacionado:** `TC-18`
- **Entorno:** Windows 11 · Chrome
- **Pasos para reproducir:**
  1. Iniciar sesión con `problem_user`.
  2. Agregar un producto al carrito y avanzar a `Checkout`.
  3. Ingresar un valor en *First Name* (ej. `Tomas`).
  4. Intentar ingresar un valor en *Last Name* (ej. `Celli`).
  5. Hacer clic en `Continue`.
- **Resultado actual:** Al escribir en *Last Name*, se modifica el campo *First Name*, *Last Name* queda vacío y al presionar `Continue` arroja *"Error: Last Name is required"*, impidiendo completar la compra.
- **Resultado esperado:** Cada campo debe almacenar su propio valor de forma independiente y permitir continuar al resumen de compra.
