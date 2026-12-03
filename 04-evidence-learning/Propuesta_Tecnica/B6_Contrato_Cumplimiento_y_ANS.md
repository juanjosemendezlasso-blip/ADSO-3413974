# B6. Lista contractual, matriz de cumplimiento y ANS

## 1. Lista de verificación contractual
| N.º | Elemento | Estado |
|---:|---|---|
| 1 | Identificación legal de las partes y representantes | Pendiente |
| 2 | Objeto y descripción del servicio | Pendiente |
| 3 | Alcance, exclusiones, entregables y aceptación | Pendiente |
| 4 | Precio, impuestos, pagos y facturación | Pendiente |
| 5 | Cronograma, hitos, dependencias y cambios | Pendiente |
| 6 | Protección de datos, confidencialidad y tratamiento | Pendiente |
| 7 | Propiedad intelectual, licencias de terceros y derechos de uso | Pendiente |
| 8 | Garantía, mantenimiento, soporte y exclusiones | Pendiente |
| 9 | ANS, medición, reportes, incidentes y compensaciones | Pendiente |
| 10 | Terminación, transición, entrega de datos y controversias | Pendiente |

## 2. Matriz de cumplimiento de términos de referencia
| Requisito | Criterio | Estado actual | Evidencia necesaria |
|---|---|---|---|
| 30 usuarios concurrentes | Soportar 30 sesiones en escenario acordado | Pendiente de prueba | Informe de carga |
| Disponibilidad 99,5 % | Medición mensual | Propuesto | Reporte de monitoreo |
| Seguridad | HTTPS, roles, hash, logs y acceso mínimo | Diseñado / pendiente de prueba | Pruebas y configuración |
| Respaldos diarios | 30 copias, ubicación separada, RTO 4 h, RPO 24 h | Propuesto | Logs y simulacro |
| Gestión y asignación | Registro y asignación automática | Requisito documentado | Pruebas funcionales |
| Tiempo real | Estados por WebSockets | Propuesto | Prueba de integración y latencia |

“Propuesto” y “pendiente de prueba” no equivalen a cumplimiento demostrado.

## 3. Acuerdo de Nivel de Servicio propuesto
| Métrica | Objetivo | Medición | Evidencia |
|---|---|---|---|
| Disponibilidad | ≥ 99,5 % mensual | `(minutos del periodo - minutos caídos) / minutos del periodo × 100` | Reporte mensual |
| Respuesta de consulta | ≤ 3 s | Medición bajo carga acordada | Informe de pruebas |
| Recuperación | RTO ≤ 4 h; RPO ≤ 24 h | Simulacro de recuperación | Acta y registros |

La asignación automática conserva el objetivo de ≤ 2 s y debe estar en criterios funcionales de aceptación.

## 4. Temas pendientes de negociación
Definir incidentes y severidades; horario y canales de soporte; tiempos de primera respuesta y solución; exclusiones de disponibilidad; créditos/compensaciones si se pactan; frecuencia de reportes y mecanismo de disputa. Este ANS no está vigente hasta aprobación y firma.
