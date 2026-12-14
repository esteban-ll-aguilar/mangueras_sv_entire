# Fase 4 — Modelo de amenazas, IriusRisk y árbol de ataque

**Semana 12:** 4–8 de enero de 2027

## 1. Modelo listo para registrar en IriusRisk

La siguiente tabla es la especificación reproducible del modelo. Puede cargarse manualmente en IriusRisk o trasladarse a la plantilla de modelo de amenazas del EVA. No se afirma que exista una cuenta IriusRisk conectada ni se inventa un reporte exportado.

### Componentes

| ID | Componente IriusRisk | Tipo | Tecnología | Confianza |
|---|---|---|---|---|
| C-01 | Cliente Flutter | User/client | Flutter Web/Mobile | No confiable respecto a datos enviados |
| C-02 | Supabase Auth | Identity provider | GoTrue/Auth | Servicio confiable externo |
| C-03 | API PostgREST/RPC | API/service | Supabase | Frontera de autorización |
| C-04 | PostgreSQL | Data store | Supabase DB | Confianza alta, RLS obligatoria |
| C-05 | Storage | File store | Supabase Storage | Confianza condicionada por políticas |
| C-06 | Nginx runtime | Web server | nginx-unprivileged:alpine | Contenedor no root |

### Relaciones y flujos

| Origen | Destino | Flujo | Protocolo/dato | Amenazas principales |
|---|---|---|---|---|
| C-01 | C-02 | Login/registro | HTTPS, email/contraseña | S, D |
| C-02 | C-01 | Sesión | JWT/refresh token | S, I, T |
| C-01 | C-03 | Consultas | HTTPS + Bearer JWT | S, T, I |
| C-03 | C-04 | Datos | SQL/RLS/RPC | T, I, E, R |
| C-01 | C-05 | Imágenes | HTTPS + JWT | T, I, D |
| C-06 | C-01 | Aplicación web | HTTP 8080 | T, I, D |

### Contramedidas para registrar

| Amenaza | Contramedida IriusRisk | Requisito | Estado |
|---|---|---|---|
| S: credential stuffing | Rate limiting, MFA y alertas Auth | RS-01/02 | Propuesto |
| T/E: cambio de rol | RLS `WITH CHECK`, autorización en RPC y allowlist de campos | RS-05 | Parcial/verificado |
| I: IDOR | RLS por `auth.uid()` y pruebas BOLA | RS-05 | Verificado en APE-02 |
| T/D: venta concurrente | `FOR UPDATE`, cálculo server-side, `CHECK stock >= 0` | RS-06/07 | Parcial |
| R: negación | `audit_log` append-only y envío separado | RS-09 | Propuesto |
| I: errores | Mapper de errores genéricos en cliente | RS-10 | Pendiente |
| D: dependencias | SAST/SCA, Trivy y política de actualización | RS-08 | SAST/Trivy verificados |

## 2. Árbol de ataque del riesgo crítico

**Objetivo:** convertir una cuenta cliente en administrador y ejecutar una venta privilegiada.

```mermaid
flowchart TD
  G[Objetivo: ejecutar operación administrativa como cliente]
  G --> OR1[OR: alterar autorización]
  G --> OR2[OR: reutilizar sesión privilegiada]
  G --> OR3[OR: abusar de lógica de negocio]

  OR1 --> A1[PATCH profiles con role=admin]
  OR1 --> A2[Manipular token o claim de rol]
  OR2 --> A3[Credential stuffing contra Auth]
  OR2 --> A4[Robo de refresh/access token]
  OR3 --> A5[Invocar sell_order sin rol]
  OR3 --> A6[Manipular precio/cantidad o concurrencia]

  A1 --> C1[Mitigación: RLS WITH CHECK + solo admin + prueba 403]
  A2 --> C2[Mitigación: firma, issuer, audience, exp y aal]
  A3 --> C3[Mitigación: rate limit + MFA + alertas]
  A4 --> C4[Mitigación: almacenamiento seguro + revocación + timeout]
  A5 --> C5[Mitigación: is_admin() en RPC]
  A6 --> C6[Mitigación: precio server-side + FOR UPDATE + stock >= 0]
```

## 3. Comparación manual vs. herramienta

| Aspecto | STRIDE manual | IriusRisk | Resultado de este proyecto |
|---|---|---|---|
| Cobertura | Depende de la revisión humana | Sugiere patrones por componente/flujo | Se compararon amenazas AM-01–AM-10 |
| Trazabilidad | Matriz y requisitos escritos | Componentes, amenazas y controles relacionados | Mapeo a RS-01–RS-10 |
| Repetibilidad | Requiere plantilla/versionado | Proyecto versionado y reporte exportable | Tabla lista para registrar |
| Limitación | Puede omitir patrones | Puede generar falsos positivos | Validación contra código y Supabase |
| Entrega | DFD + matriz | Reporte y árbol | Modelo documentado en este archivo |

## 4. Checklist de registro y exportación

| Paso | Evidencia esperada | Estado documental |
|---:|---|---|
| 1 | Crear proyecto `Mangueras SV - APE-04` | Especificado |
| 2 | Registrar C-01 a C-06 | Completo en tabla |
| 3 | Registrar flujos y límites | Completo en tabla |
| 4 | Generar amenazas sugeridas | Comparadas con STRIDE |
| 5 | Asociar contramedidas RS-01–RS-10 | Completo |
| 6 | Revisar árbol de ataque crítico | Completo en Mermaid |
| 7 | Exportar reporte de IriusRisk | Requiere acceso externo a la cuenta |

## 5. Pregunta de control 4

STRIDE clasifica amenazas por propiedades de seguridad y es útil para una revisión sistemática del DFD. PASTA es un enfoque centrado en riesgo y negocio que conecta activos, escenarios y ataque; resulta útil cuando se necesita justificar impacto y controles frente al negocio. LINDDUN se especializa en privacidad: enlazabilidad, identificabilidad, no repudio, detectabilidad, divulgación, falta de consentimiento y no conformidad. IriusRisk aporta biblioteca, trazabilidad y automatización de reportes, pero no reemplaza la validación del equipo: puede sugerir amenazas genéricas y requiere ajustar componentes, contexto y evidencia real.

## Resultado

El modelo está completo como artefacto documental y alternativo a la carga en IriusRisk. La única actividad que depende de una cuenta externa no disponible en el repositorio es la exportación literal desde la plataforma; no se presenta un archivo o captura falsa como si se hubiera generado allí.
