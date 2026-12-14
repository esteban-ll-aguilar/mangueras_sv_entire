# Fase 3 — Catálogo de casos de abuso

**Semana 11:** 14–18 de diciembre de 2026

## 1. Actores maliciosos

| Actor | Motivación | Capacidades realistas | Activos objetivo |
|---|---|---|---|
| A-01 Cliente autenticado abusivo | Obtener descuentos, inventario o privilegios | Puede usar su JWT, inspeccionar peticiones y cambiar parámetros | `profiles`, `orders`, `product`, `sell_order` |
| A-02 Atacante externo | Obtener cuentas o información | Puede automatizar login, probar endpoints públicos y enviar entradas | Auth, API, catálogo, Storage |
| A-03 Usuario interno comprometido | Manipular catálogo o negar acciones | Tiene una cuenta válida; intenta exceder su rol | Precios, stock, pedidos, logs |

## 2. Catálogo de casos de abuso

### AB-01 — Escalada de cliente a administrador

| Campo | Descripción |
|---|---|
| Actor | A-01 Cliente autenticado |
| Intención | Cambiar `role=cliente` a `role=admin` mediante PATCH |
| Precondiciones | Cuenta cliente válida; endpoint `profiles` accesible |
| Flujo | Manipular body JSON, enviar PATCH y consultar nuevamente el perfil |
| Consecuencia | Acceso a catálogo, ventas e información de otros usuarios |
| Control existente | RLS `Admin update profiles`, `WITH CHECK (public.is_admin())` |
| Brecha/residual | Requiere regresión tras migraciones y allowlist de campos |
| Requisito | RS-05 |
| Prioridad | Crítica |

### AB-02 — IDOR horizontal de pedidos

| Campo | Descripción |
|---|---|
| Actor | A-01 Cliente autenticado |
| Intención | Consultar o modificar un pedido de otro usuario |
| Precondiciones | Conocer o adivinar UUID de pedido |
| Flujo | Cambiar `id=eq.<uuid-ajeno>` en GET/PATCH |
| Consecuencia | Divulgación o modificación de datos personales/comerciales |
| Control existente | Política de `orders`: `auth.uid() = user_id or is_admin()` |
| Evidencia | APE-02: objeto ajeno devuelve `[]`/403 |
| Requisito | RS-05 |
| Prioridad | Alta |

### AB-03 — Venta con precio o stock manipulado

| Campo | Descripción |
|---|---|
| Actor | A-01 o A-03 |
| Intención | Pagar menos, vender sin stock o producir stock negativo |
| Precondiciones | Pedido pendiente y acceso a endpoint de venta |
| Flujo | Alterar `unit_price`, cantidades o enviar peticiones concurrentes |
| Consecuencia | Pérdida económica, inventario inconsistente o denegación |
| Control existente | RPC `sell_order`, `FOR UPDATE`, validación de stock |
| Brecha/residual | Probar que el total siempre se calcula con precio oficial y añadir `CHECK (stock_quantity >= 0)` |
| Requisitos | RS-06, RS-07 |
| Prioridad | Alta |

### AB-04 — Fuerza bruta y reutilización de sesión

| Campo | Descripción |
|---|---|
| Actor | A-02 |
| Intención | Obtener credenciales o aprovechar una sesión abandonada |
| Precondiciones | Endpoint Auth accesible y contraseña débil/reutilizada |
| Flujo | Automatizar intentos, robar almacenamiento local o usar token expirado |
| Consecuencia | Suplantación, acceso a datos y operaciones no autorizadas |
| Control existente | Supabase Auth, firma, expiración y controles de sesión administrados por el proveedor |
| Brecha/residual | Control delegado a Supabase; conservar la configuración documentada y no exigir una implementación local equivalente |
| Requisitos | RS-01, RS-02, RS-03 |
| Prioridad | Alta |

### AB-05 — Subida de archivo abusiva en Storage

| Campo | Descripción |
|---|---|
| Actor | A-02 o cliente autenticado |
| Intención | Cargar archivo ejecutable, demasiado grande o consumir cuota |
| Precondiciones | Bucket `inventory-images` y endpoint upload accesibles |
| Flujo | Enviar MIME/extensión falsa, archivo grande o muchas cargas |
| Consecuencia | Consumo de recursos, contenido malicioso o divulgación |
| Control existente | Bucket privado y políticas admin en hardening |
| Brecha/residual | Falta documentar allowlist de MIME, tamaño y cuota |
| Requisito | RS-08 |
| Prioridad | Media |

### AB-06 — Repudio de una operación administrativa

| Campo | Descripción |
|---|---|
| Actor | A-03 o cuenta admin comprometida |
| Intención | Negar un cambio de precio, stock o venta |
| Precondiciones | Operación autorizada sin registro inmutable |
| Flujo | Ejecutar acción y eliminar/alterar evidencia local |
| Consecuencia | No se puede investigar actor, momento ni valores previos |
| Control existente | Logs de aplicación no constituyen `audit_log` verificable |
| Brecha/residual | Crear tabla de auditoría append-only con actor y UTC |
| Requisito | RS-09 |
| Prioridad | Media-alta |

## 3. Matriz caso–control–requisito

| Caso | Amenaza STRIDE | Control preventivo | Control detectivo | Requisito | Estado |
|---|---|---|---|---|---|
| AB-01 | Elevación (E) | RLS + `WITH CHECK` + allowlist | Prueba PATCH y auditoría | RS-05 | Parcial/verificable |
| AB-02 | Divulgación (I) | RLS por `auth.uid()` | Prueba GET ajeno | RS-05 | Verificado en APE-02 |
| AB-03 | Manipulación/Denegación (T/D) | RPC transaccional y `FOR UPDATE` | Prueba concurrente | RS-06/07 | Parcial |
| AB-04 | Suplantación (S) | MFA, rate limit, timeout | Alertas y logs Auth | RS-01/02/03 | Brecha |
| AB-05 | Denegación/Manipulación (D/T) | Bucket privado, allowlist, cuota | Métricas de Storage | RS-08 | Parcial |
| AB-06 | Repudio (R) | `audit_log` append-only | Consulta por actor/UTC | RS-09 | Brecha |

## 4. Pregunta de control

Un caso de abuso complementa un caso de uso porque describe el comportamiento desde la intención del atacante: actor, precondiciones, pasos, consecuencia y controles. El catálogo es útil cuando cada escenario se vincula a un requisito medible y se marca honestamente si el control existe, es parcial o falta.
