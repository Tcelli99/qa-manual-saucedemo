# 05 — Inteligencia Artificial Aplicada al Proceso de QA

En este proyecto se integraron asistentes de IA generativa (**ChatGPT** y **Claude**) como apoyo al trabajo de QA Manual para acelerar el diseño de pruebas y mejorar la cobertura de escenarios de borde, manteniendo siempre la **validación humana** sobre cada caso ejecutado.

## Casos de uso aplicados

### 1. Derivación de escenarios de borde a partir de historias de usuario
**Prompt base utilizado:**
> *"Actuá como un QA Senior. Dada la historia de usuario 'Como cliente quiero completar el checkout de mi carrito para finalizar la compra', listá 8 escenarios negativos y de borde que suelen pasarse por alto en e-commerce web (validaciones, estado del carrito, cálculos y navegación)."*

**Resultado aplicado:** permitió incorporar rápidamente el caso `TC-17` (checkout con carrito vacío), que derivó en el hallazgo real de `BUG-03`.

### 2. Revisión de cobertura contra criterios de aceptación
Se contrastaron los 5 requerimientos (`REQ-01` a `REQ-05`) contra la lista inicial de casos de prueba para detectar huecos de cobertura antes de ejecutar la suite (por ejemplo, agregar `TC-06` de acceso directo a URL privada sin sesión y `TC-13` de persistencia tras recargar página).

### 3. Estandarización de reportes de bugs
A partir de notas rápidas tomadas durante el testing exploratorio, se utilizó IA para estructurar los tickets bajo un formato uniforme de **Jira** (Severidad, Prioridad, Precondiciones, Pasos numerados, Resultado actual vs. esperado), asegurando reportes claros y reproducibles para desarrollo.
