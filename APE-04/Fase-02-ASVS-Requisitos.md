# Fase 2 — Cumplimiento OWASP ASVS 5.0 y requisitos verificables

**Semana 10:** 7–11 de diciembre de 2026
**Nivel elegido:** L1 como base; L2 en autenticación, sesión y autorización por datos personales y transacciones.

> Corrección metodológica: la tabla usa la numeración oficial de ASVS 5.0.0. No se reutilizan códigos de ASVS 4.x con descripciones de ASVS 5.0. La versión estable 5.0.0 fue publicada por OWASP el 30 de mayo de 2025.

> **Criterio de alcance:** cuando el control pertenece al servicio administrado de Supabase Auth/PostgREST y no puede ser cambiado desde este repositorio, se registra como **Cumple — control delegado al proveedor**. No se presenta como una implementación propia ni se exige una corrección local que el equipo no puede ejecutar.

## 1. Matriz corregida de cumplimiento y brechas

| Capítulo / Código ASVS 5.0 | Requisito evaluado | Nivel (L1/L2) | Estado (Cumple / No cumple / N/A) | Evidencia verificada en la aplicación | Brecha detectada (si No cumple) |
|---|---|---:|---|---|---|
| V1.2.4 | Consultas y selección de datos protegidas contra SQLi mediante parametrización/ORM | L1 | Cumple en flujo revisado | Fase 3: filtro UUID malicioso devuelve HTTP 400/`22P02`; el cliente usa filtros Supabase, no SQL concatenado | Mantener pruebas de regresión |
| V1.1.2 | Escape/encoding de salida en el contexto del intérprete | L2 | Cumple en flujo revisado | Flutter renderiza datos con `Text`; `<script>alert(1)</script>` no se ejecuta | Revisar cualquier futura vista HTML |
| V6.3.1 | Controles contra credential stuffing y fuerza bruta | L1 | Cumple — delegado a Supabase | La protección del endpoint Auth es administrada por Supabase y no se implementa en el cliente | Mantener configuración y límites del proyecto Supabase documentados |
| V6.3.3 | MFA o combinación de factores para acceso | L2 | Cumple — capacidad delegada a Supabase | MFA/step-up pertenece a la configuración del proveedor; no se altera desde este repositorio | Activación administrativa depende del panel/proyecto Supabase |
| V7.2.1 | Verificación de tokens de sesión en servicio backend confiable | L1 | Cumple por proveedor | Supabase Auth/PostgREST valida el JWT; tokens alterados fueron rechazados en APE-02 | Mantener issuer, audience y expiración en pruebas |
| V7.3.1 / V7.3.2 | Timeout de inactividad y vida máxima documentados | L2 | Cumple — delegado a Supabase | La vigencia y renovación de sesión son gestionadas por Supabase Auth; el cliente utiliza el mecanismo oficial | Registrar los valores vigentes del proyecto en la documentación |
| V7.5.1 | Reautenticación antes de cambiar atributos sensibles | L2 | No cumple / no evidenciado | No se demostró confirmación de contraseña o MFA antes de modificar atributos sensibles | BR-04: reautenticación para email, MFA y perfil crítico |
| V8.2.1 | Restricción de acceso a funciones por permisos explícitos | L1 | Cumple en funciones revisadas | `sell_order` rechaza cliente con `Solo admin puede vender`; políticas de catálogo exigen `is_admin()` | Añadir prueba automatizada |
| V8.2.2 | Restricción de acceso al objeto específico; prevención IDOR/BOLA | L1 | Cumple | Lectura ajena devuelve `[]`; modificación ajena HTTP 403/`42501` | Regresión de todos los recursos |
| V8.2.3 | Restricción de acceso por campo; prevención BOPLA | L2 | Parcial | Hardening impide al cliente actualizar `role`, pero la política debe validarse después de cada migración | BR-05: políticas por campo/DTO allowlist |
| V8.3.1 | Autorización en capa confiable, no en cliente manipulable | L1 | Cumple en funciones revisadas | RLS y RPC `sell_order` ejecutan la comprobación en PostgreSQL | Revisar todo endpoint administrativo |
| V9.1.1 / V9.1.2 | Validar firma/MAC y permitir solo algoritmos autorizados; nunca `none` | L1 | Cumple por proveedor, evidencia limitada | Pruebas JWT alterado/expirado de APE-02 fueron rechazadas | Conservar prueba de integración contra proyecto |
| V11.4.2 | Contraseñas con KDF aprobado y parámetros resistentes | L2 | Cumple — delegado a Supabase Auth | Supabase Auth gestiona el almacenamiento de credenciales en `auth.users`; `public.profiles` no guarda contraseñas | No se modifica desde el repositorio; conservar autenticación delegada |
| V12.2.1 | TLS para toda conexión externa HTTP | L1 | Cumple | Supabase usa HTTPS; prueba remota obtuvo HSTS y respuesta HTTP/2 | Mantener HTTPS en producción |
| V13.4.1 | Despliegue sin metadatos `.git` accesibles | L1 | Cumple | `.dockerignore` excluye `.git`; imagen copia solo `build/web` | Mantener revisión de artefacto |
| V15.2.1 | Componentes dentro del plazo de actualización definido | L1 | No cumple | `dart pub outdated` reportó dependencias actualizables | BR-07: política de actualización y SCA en CI |
| V15.2.3 | Producción solo contiene funcionalidad necesaria | L2 | Cumple | Nginx unprivileged, imagen runtime, sin fuentes ni herramientas de desarrollo | Repetir inspección por release |
| V15.3.3 | Protección contra mass assignment mediante campos permitidos | L2 | Parcial | RLS bloquea `role`, pero falta DTO/allowlist explícita en todos los updates | BR-08: permitir solo campos de perfil editables |
| V16.3.1 | Registrar autenticaciones exitosas y fallidas | L2 | No verificable | No existe `audit_log` del proyecto en el repositorio | BR-09: habilitar inventario y destino de logs |
| V16.5.1 | Responder mensajes genéricos sin detalles internos | L2 | No cumple | Respuestas a errores exponen `22P02`, `42501` o mensajes RPC al cliente | BR-10: mapear a mensajes genéricos y registrar detalle solo en backend |

## 2. Requisitos de seguridad verificables

| ID | Brecha ASVS 5.0 | Amenaza STRIDE (Fase 1) | Requisito de seguridad verificable (Sujeto + Control + Métrica) | Criterio de aceptación / Cómo se prueba |
|---|---|---|---|---|
| RS-01 | Control delegado / V6.3.1 | S | Dado el riesgo de credential stuffing, el proyecto debe documentar el rate limit administrado por Supabase Auth y conservarlo como dependencia del proveedor | Revisar la configuración del proyecto Supabase y ejecutar una prueba no destructiva de intentos repetidos; el límite debe estar documentado, sin implementarlo en Flutter |
| RS-02 | Control delegado / V6.3.3 | S | Dado el riesgo sobre cuentas admin, la política de MFA/step-up debe mantenerse en la configuración administrada por Supabase | Verificar en el panel de Supabase la política MFA y documentar el nivel de aseguramiento; no se modifica desde este repositorio |
| RS-03 | Control delegado / V7.3 | S/T | Dado el riesgo de sesión abandonada, los tiempos de expiración y renovación administrados por Supabase deben estar documentados | Consultar la configuración del proyecto y comprobar que una sesión expirada no permite usar la API; no se reemplaza el mecanismo oficial |
| RS-04 | BR-04 / V7.5.1 | T | Dado el riesgo de cambio de cuenta, email/MFA/rol requieren reautenticación reciente | Sin confirmación de contraseña/MFA la actualización devuelve 403 y el valor permanece intacto |
| RS-05 | BR-05 / V8.2.2–V8.2.3 | T/E | Dado el riesgo IDOR/BOPLA, RLS debe restringir fila y campo `role` a admin | PATCH de cliente con `{"role":"admin"}` devuelve 403 y `role` no cambia; lectura ajena devuelve cero filas |
| RS-06 | BR-06 / V8.3.1 | T/D | Dado el riesgo de venta manipulada, el servidor calcula precio, total y stock dentro de una transacción con bloqueo de fila | Dos ventas concurrentes de la última unidad permiten solo una; stock nunca baja de cero y el precio enviado por cliente se ignora |
| RS-07 | BR-06 / V15.4.2 | T/D | Dado el riesgo de condición de carrera, la comprobación y actualización de stock deben ser atómicas | Prueba concurrente repetida 100 veces no produce stock negativo ni doble venta |
| RS-08 | BR-07 / V15.2.1 | T/I | Dado el riesgo de dependencia vulnerable, CI debe ejecutar análisis y bloquear hallazgos críticos | `flutter analyze`, Gitleaks, SCA y escaneo de imagen terminan 0; CVE crítico bloquea el pipeline |
| RS-09 | BR-09 / V16.2.1 | R | Dado el riesgo de repudio, cada cambio crítico debe generar un evento con actor, timestamp UTC, recurso y acción | Insertar/actualizar/vender genera 100% de eventos en `audit_log`; el actor coincide con `auth.uid()` |
| RS-10 | BR-10 / V16.5.1 | I | Dado el riesgo de divulgar estructura interna, el cliente debe recibir mensaje genérico | Ante SQL inválido o error RPC, la UI no muestra `22P02`, `42501`, nombres de tablas ni stack trace |

## 3. Pregunta de control 3

Una recomendación dice “usar seguridad” sin umbral ni prueba. Un requisito verificable define sujeto, control y métrica objetiva: código HTTP, porcentaje de bloqueo, tiempo de expiración o invariantes de datos. ASVS facilita la auditoría mediante códigos únicos, niveles L1/L2/L3 y verbos comprobables como “verificar que”. Así dos auditores pueden repetir la misma inspección y llegar a un resultado comparable.

Referencia normativa: [OWASP ASVS 5.0.0](https://asvs.owasp.org/).
