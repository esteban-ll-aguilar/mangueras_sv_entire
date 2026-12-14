# Fase 1 — DFD, STRIDE y priorización DREAD

**Semana 9:** 30 de noviembre–4 de diciembre de 2026

## 1. Diagrama de flujo de datos

```mermaid
flowchart LR
  subgraph TB1["Límite de confianza: dispositivo del usuario"]
    C[Cliente]
    A[Administrador]
    UI[Flutter Web/Mobile\nUI + sesión Supabase]
    C -->|credenciales / consultas| UI
    A -->|credenciales / operaciones admin| UI
  end

  subgraph TB2["Límite de confianza: servicios Supabase"]
    AUTH[Supabase Auth\nJWT / refresh token]
    API[PostgREST + RPC\nRLS + funciones server-side]
    DB[(PostgreSQL)]
    ST[(Storage\ninventory-images)]
  end

  UI -->|HTTPS: signIn, signUp| AUTH
  AUTH -->|access token| UI
  UI -->|HTTPS + JWT| API
  API -->|consultas parametrizadas / RLS| DB
  UI -->|archivos de inventario| ST
  DB -->|profiles, product, orders, order_items| API
```

### Inventario del DFD

| ID | Elemento | Tipo | Datos | Límite |
|---|---|---|---|---|
| E-01 | Cliente | Actor | correo, contraseña, perfil, pedidos | Externo → cliente |
| E-02 | Administrador | Actor privilegiado | catálogo, inventario, ventas | Externo → cliente |
| P-01 | Flutter | Proceso | UI, validaciones, sesión | Cliente |
| P-02 | Supabase Auth | Proceso | credenciales, JWT, refresh | Supabase |
| P-03 | PostgREST/RPC | Proceso | API, RLS, `sell_order` | Supabase |
| D-01 | `profiles` | Almacén | identidad, correo, rol | Supabase |
| D-02 | `product`, `brand`, `category` | Almacén | catálogo, precios, stock | Supabase |
| D-03 | `orders`, `order_items` | Almacén | pedidos, cantidades, totales | Supabase |
| D-04 | Storage | Almacén | imágenes de inventario | Supabase |

## 2. Matriz STRIDE

| ID | Elemento | S | T | R | I | D | E | Amenaza concreta | Control actual / brecha |
|---|---|---|---|---|---|---|---|---|---|
| AM-01 | Auth | ✓ |  |  | ✓ |  |  | Credential stuffing contra `/auth/v1/token` | Rate limit y anti-automatización delegados a Supabase |
| AM-02 | JWT/sesión | ✓ | ✓ |  | ✓ |  |  | Robo o alteración de token | Firma, expiración y renovación delegadas a Supabase |
| AM-03 | `profiles` |  | ✓ |  | ✓ |  | ✓ | PATCH cambia `role` o datos ajenos | RLS endurecida; regresión debe probarse |
| AM-04 | `orders` |  | ✓ |  | ✓ |  |  | IDOR de pedidos o manipulación de total | RLS limita filas; precio server-side debe comprobarse |
| AM-05 | `sell_order` |  | ✓ | ✓ |  | ✓ | ✓ | Venta duplicada o stock negativo por concurrencia | `FOR UPDATE` y validación de stock existentes |
| AM-06 | API |  |  |  | ✓ |  |  | Códigos PostgreSQL revelan detalles internos | El cliente recibe `22P02`/`42501` en algunos errores |
| AM-07 | Storage | ✓ | ✓ |  | ✓ | ✓ |  | Subir archivo no autorizado o consumir cuota | Bucket endurecido; falta cuota/tipo/tamaño documentado |
| AM-08 | Catálogo |  | ✓ |  |  |  | E | Usuario no admin cambia precio/stock | Políticas admin en migración de hardening |
| AM-09 | Logs |  |  | ✓ | ✓ |  |  | Actor niega una venta o cambio | No existe `public.audit_log` verificado |
| AM-10 | Docker/web |  | ✓ |  | ✓ | ✓ |  | Dependencia vulnerable o servidor mal configurado | Imagen no root y Trivy final 0 HIGH/CRITICAL |

## 3. Priorización DREAD

Escala: 1 bajo, 3 medio, 5 alto. El promedio es `(D daño + R reproducibilidad + E explotabilidad + A afectados + D descubribilidad) / 5`.

| Prioridad | ID | Daño | Reprod. | Expl. | Afectados | Descubr. | Promedio | Riesgo inherente | Estado actual |
|---:|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | AM-03 Elevación de rol/IDOR | 5 | 4 | 4 | 5 | 5 | **4.6** | Crítico | Mitigado en migración; requiere regresión |
| 2 | AM-05 Venta/stock concurrente | 5 | 4 | 4 | 4 | 4 | **4.2** | Alto | Parcialmente controlado por RPC |
| 3 | AM-01 Fuerza bruta | 4 | 4 | 4 | 5 | 4 | **4.2** | Alto | Control delegado; revisar configuración del proveedor |
| 4 | AM-02 Robo de sesión | 5 | 3 | 3 | 4 | 4 | **3.8** | Alto | Controles Auth delegados; documentar alcance móvil |
| 5 | AM-06 Errores detallados | 3 | 5 | 5 | 3 | 5 | **4.2** | Alto | Brecha de mensajes genéricos |
| 6 | AM-09 Repudio | 4 | 3 | 3 | 3 | 4 | **3.4** | Medio | Sin auditoría persistente |
| 7 | AM-07 Storage | 3 | 3 | 3 | 3 | 3 | **3.0** | Medio | Requiere límites de cuota/tipo |

La prioridad de remediación considera el promedio y la criticidad del activo: AM-03, AM-05 y AM-01 son las tres amenazas principales.

## 4. Preguntas de control

### 1. ¿Por qué modelar sobre el DFD?

El DFD muestra procesos, flujos, almacenes y límites de confianza, por lo que permite identificar amenazas aunque el código cambie. Los límites marcan dónde cambia la autoridad: cruzarlos obliga a validar identidad, integridad y trazabilidad. Un flujo de credenciales puede sufrir suplantación; un proceso sin auditoría puede sufrir repudio.

### 2. ¿Qué aportan STRIDE y DREAD?

STRIDE clasifica el tipo de amenaza: suplantación, manipulación, repudio, divulgación, denegación y elevación. DREAD convierte el análisis en una prioridad comparable. La priorización evita invertir primero en problemas de bajo impacto cuando existen controles que reducen riesgos críticos como elevación de privilegios o venta concurrente.
