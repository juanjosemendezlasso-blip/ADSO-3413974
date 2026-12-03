# B3. Propuesta técnica – SIGMAVITAL / SGA

**Versión:** 1.1 | **Fecha:** 3 de diciembre de 2026 | **Escenario:** Variante B  
**Estado:** propuesta académica para revisión y negociación; no es contrato ni certificación.

## 1. Resumen ejecutivo
Se propone diseñar, desarrollar y desplegar SIGMAVITAL como aplicación web centralizada para solicitudes de emergencia, ambulancias TAB/TAM, asignación, personal, seguimiento y reportes. Se dimensiona para 120 usuarios registrados, 30 concurrentes, dos sedes y disponibilidad mensual objetivo de 99,5 %. El costo estimado del primer año con contingencia es $47.865.024 COP, bajo el tope de $70.000.000 COP.

## 2. Comprensión de la necesidad
La organización requiere centralizar información operativa, reducir registros dispersos, consultar solicitudes, conocer estados de ambulancias, apoyar asignación según disponibilidad/tipo de unidad, gestionar usuarios por roles y conservar trazabilidad.

## 3. Alcance, exclusiones y supuestos
**Incluye:** registro/consulta de solicitudes; gestión TAB/TAM; asignación según reglas; gestión de personal y usuarios; autenticación/roles; actualización de estados; reportes; despliegue web y respaldos.

**Excluye inicialmente:** compra o adecuación de ambulancias; equipos médicos y GPS físicos; planes de datos GPS; aplicación móvil nativa; integraciones hospitalarias no especificadas; obras civiles y cableado.

**Supuestos:** la entidad suministra reglas y datos autorizados; existe internet en ambas sedes; el cliente valida roles y criterios; se aplican controles de datos personales; los objetivos B deben aprobarse y probarse.

## 4. Solución y arquitectura propuesta
```mermaid
flowchart TB
 S1["Sede 1: usuarios web"] -->|HTTPS 443| FW["Firewall / NGINX"]
 S2["Sede 2: usuarios web"] -->|HTTPS 443| FW
 FW --> FE["Frontend React"]
 FE -->|REST / JSON| API["Backend Laravel"]
 FE <-->|WebSockets| API
 API -->|SQL| DB[("PostgreSQL")]
 API --> LOG["Registros y auditoría"]
 MON["Prometheus / Grafana"] --> API
 MON --> DB
 DB --> BK["Respaldo externo diario"]
 subgraph VPS["VPS Ubuntu + Docker"]
 FW
 FE
 API
 DB
 LOG
 MON
 end
```
La base de datos no se expone directamente a internet. Los componentes son una selección propuesta, no implementación confirmada.

## 5. Especificaciones técnicas
| Elemento | Objetivo |
|---|---|
| Usuarios | 120 registrados |
| Concurrencia | 30 simultáneos |
| Sedes | 2 |
| Disponibilidad | 99,5 % mensual |
| Consulta | ≤ 3 s |
| Asignación automática | ≤ 2 s |
| Comunicación | HTTPS 443, REST/JSON y WebSockets |
| Base de datos | PostgreSQL |
| Respaldo | Diario, 30 copias, ubicación separada |
| Recuperación | RTO ≤ 4 h; RPO ≤ 24 h |

## 6. Metodología, EDT y cronograma
Se propone enfoque iterativo con hitos de aprobación por fase: requisitos, diseño, construcción, integración, pruebas y despliegue.

| ID | Tarea | Duración días hábiles | Predecesora |
|---|---|---:|---|
| A | Levantamiento y validación de requisitos | 4 | — |
| B | Arquitectura y diseño técnico | 4 | A |
| C | Diseño de datos y API | 5 | B |
| D | Infraestructura y seguridad | 3 | B |
| E | Desarrollo frontend | 8 | C |
| F | Desarrollo backend | 10 | C, D |
| G | Integración | 4 | E, F |
| H | Pruebas funcionales, rendimiento y seguridad | 5 | G |
| I | Documentación y capacitación | 3 | H |
| J | Despliegue y aceptación | 2 | I |

Ruta crítica propuesta: A–B–C–F–G–H–I–J, duración 37 días hábiles. D y E tienen holgura de 2 días.

| Tarea | Inicio temprano | Fin temprano | Inicio tardío | Fin tardío | Holgura |
|---|---:|---:|---:|---:|---:|
| A | 0 | 4 | 0 | 4 | 0 |
| B | 4 | 8 | 4 | 8 | 0 |
| C | 8 | 13 | 8 | 13 | 0 |
| D | 8 | 11 | 10 | 13 | 2 |
| E | 13 | 21 | 15 | 23 | 2 |
| F | 13 | 23 | 13 | 23 | 0 |
| G | 23 | 27 | 23 | 27 | 0 |
| H | 27 | 32 | 27 | 32 | 0 |
| I | 32 | 35 | 32 | 35 | 0 |
| J | 35 | 37 | 35 | 37 | 0 |

Revisar el cálculo cuando se definan calendario laboral, recursos y fechas reales.

## 7. Equipo y roles
| Rol | Responsabilidad |
|---|---|
| Product Owner / contraparte | Priorizar necesidades y aceptar entregables |
| Líder técnico / arquitecto | Arquitectura y decisiones técnicas |
| Desarrollador frontend | Interfaz y consumo de API |
| Desarrollador backend | Reglas, API, seguridad y persistencia |
| QA / tester | Pruebas y registro de defectos |
| DevOps | Despliegue, monitoreo y respaldos |
| Analista | Requisitos, trazabilidad y documentación |

Asignación nominal pendiente de confirmar con el equipo.

## 8. Costos
| Concepto | COP |
|---|---:|
| Costo año 1 con IVA estimado | $45.993.024 |
| Contingencia | $1.872.000 |
| Total año 1 | $47.865.024 |
| Tope | $70.000.000 |
| Saldo | $22.134.976 |

Los detalles están en B2. B2 reemplaza la reserva plana de A6.

## 9. Riesgos y respuestas
| Riesgo | Prob. | Impacto COP | Valor esperado COP | Respuesta |
|---|---:|---:|---:|---|
| Cambio de tarifa/demora VPS | 30 % | $2.000.000 | $600.000 | Confirmar renovación y plan de migración |
| Daño/reemplazo de estaciones | 10 % | $4.720.000 | $472.000 | Garantía y equipo alterno |
| Interrupción internet | 25 % | $600.000 | $150.000 | Validar enlace y contingencia por sede |
| Reproceso requisitos | 30 % | $1.000.000 | $300.000 | Validar historias antes de construir |
| Reproceso integración | 30 % | $500.000 | $150.000 | Integración y pruebas tempranas |
| Falla restauración | 10 % | $2.000.000 | $200.000 | Copias externas y simulacros |
**Contingencia total: $1.872.000 COP.**

## 10. Garantías y soporte
Se propone negociar garantía correctiva de 90 días calendario desde aceptación formal, para defectos reproducibles atribuibles a entregables. Soporte propuesto: 20 horas mensuales en horario hábil, con registro de incidentes y clasificación por severidad. No son compromisos vigentes hasta firmar contrato.

## 11. Condiciones comerciales y propiedad intelectual
Pagos por hitos y aceptación documentada; cambios mediante solicitud y análisis de impacto; tratamiento de datos conforme a normativa; titularidad y derechos de uso definidos por escrito; componentes de terceros mantienen sus licencias; confidencialidad, continuidad y terminación en contrato.

## 12. Vigencia y anexos
Se propone vigencia de 30 días calendario desde emisión formal de oferta comercial. Este documento académico no es oferta vinculante. Anexos: A1–A6, B1, B2, B4, B5, B6, B7 y SRS.

## Criterios de aceptación propuestos
1. 30 usuarios concurrentes en prueba acordada.
2. Consultas ≤ 3 s bajo carga acordada.
3. Asignación automática ≤ 2 s bajo carga acordada.
4. Gestión de solicitudes, ambulancias y personal por roles.
5. Restauración con RTO ≤ 4 h y RPO ≤ 24 h.
6. Reporte mensual de disponibilidad y objetivo 99,5 %.
