# APE-04 — Modelado de amenazas y requisitos de seguridad

**Asignatura:** Software Security · **Ciclo:** 8A · **Unidad:** 2
**Práctica:** 3 (Fases 1 a 4) · **Proyecto:** Mangueras SV
**Integrantes:** Christian Leonardo Robles Maza · Esteban León Aguilar · Marilyn Lisseth Alvarado
**Docente:** Valeria Herrera Salazar
**Periodo:** 30 de noviembre de 2026 al 8 de enero de 2027

## Alcance

Este portafolio aplica la guía adjunta sobre la arquitectura real Flutter + Supabase y consolida cuatro artefactos: DFD/STRIDE/DREAD, cumplimiento OWASP ASVS 5.0, casos de abuso y modelo de amenazas con árbol de ataque.

## Correcciones realizadas

- Se corrigieron los códigos y descripciones de ASVS 5.0 para que no se mezclen con numeraciones de ASVS 4.x.
- Se separó evidencia comprobada, brecha no comprobada y control propuesto.
- Se eliminó la duplicación de IDs `RS-01` en la tabla de requisitos.
- Se vinculó cada requisito con una amenaza STRIDE, una brecha ASVS y una prueba objetiva.
- Se documentó IriusRisk mediante una especificación de modelo reproducible y una alternativa compatible con la plantilla de la guía; no se inventó una captura o exportación de una cuenta externa.

## Fases

| Fase | Entregable | Archivo |
|---|---|---|
| 1 | DFD, STRIDE y priorización DREAD | [Fase 1](Fase-01-STRIDE-DREAD.md) |
| 2 | Matriz ASVS 5.0 y requisitos verificables | [Fase 2](Fase-02-ASVS-Requisitos.md) |
| 3 | Catálogo de casos de abuso | [Fase 3](Fase-03-Casos-de-Abuso.md) |
| 4 | Modelo IriusRisk y árbol de ataque | [Fase 4](Fase-04-IriusRisk-Arbol.md) |

## Evidencia de proyecto utilizada

- [APE-02 — pruebas reales de Supabase, IDOR, SQLi/XSS y Docker](../APE-02/README.md)
- [Migración de roles, RLS y pedidos](../supabase/migrations/20261002_roles_orders.sql)
- [Migración de endurecimiento](../supabase/migrations/20261023_security_hardening.sql)
- [Informe de Fase 4 SAST/Docker](../Documents/informe-fase-4-sast-docker.md)

## Estado y ética de la evidencia

Los hallazgos están clasificados como **verificados**, **parcialmente verificados** o **pendientes de validación administrativa**. Las propuestas no se presentan como controles ya desplegados. Los escenarios de abuso son documentación académica y no contienen instrucciones para atacar sistemas de terceros.

## Preguntas de control

Las respuestas a las preguntas 1 y 2 están en Fase 1; la respuesta a la 3 está en Fase 2 y la comparación STRIDE/PASTA/LINDDUN de la 4 está en Fase 4.
