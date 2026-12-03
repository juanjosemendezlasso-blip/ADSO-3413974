# B4. Presentación a la contraparte y estrategia de negociación

## 1. Propósito
Obtener retroalimentación y buscar acuerdo preliminar sobre alcance, parámetros de Variante B, arquitectura, presupuesto, criterios de aceptación y soporte. No se presenta la propuesta como aprobada.

## 2. Guion de 10 minutos
1. Apertura y necesidad operativa (1 min).
2. Alcance: solicitudes, TAB/TAM, personal, asignación, monitoreo y reportes (1 min).
3. Parámetros: 120 usuarios, 30 concurrentes, 2 sedes y 99,5 % (1 min).
4. Arquitectura: frontend, API, base de datos, WebSockets y seguridad (2 min).
5. Respaldos, RTO y RPO (1 min).
6. Presupuesto de $47.865.024 año 1 con contingencia (1 min).
7. Riesgos y ruta crítica de 37 días hábiles (1 min).
8. Negociación, preguntas y próximos pasos (2 min).

## 3. Posición de negociación
**Ideal:** mantener alcance funcional; 30 concurrentes; 99,5 % mensual; respaldo diario, 30 copias, RTO ≤ 4 h y RPO ≤ 24 h; presupuesto estimado $47.865.024; aceptación por pruebas objetivas y pagos por hitos.

**Mínima aceptable:** mantener seguridad, trazabilidad e integridad de datos y respaldo diario; no reducir 30 concurrentes sin cambio formal de Variante B; cualquier ajuste de disponibilidad debe documentarse con impacto y aceptación; si se supera el tope, reducir alcance no crítico o reprogramar con aprobación; no aceptar responsabilidades no evaluadas.

**BATNA:** no iniciar contratación ni despliegue; mantener el diseño como propuesta, solicitar cotizaciones comparables y plantear implementación por fases. Evita compromisos sin presupuesto, infraestructura o responsabilidades claras.

## 4. Objeciones y respuestas
| Objeción | Respuesta |
|---|---|
| ¿Por qué 30 usuarios? | Es el parámetro de Variante B; se validará con prueba de carga y puede ajustarse solo mediante aprobación formal. |
| ¿El 99,5 % está garantizado? | No es resultado actual; es objetivo que requiere proveedor, monitoreo, continuidad y medición. |
| ¿Por qué contingencia? | Es la suma de probabilidad por impacto de riesgos identificados, no utilidad ni porcentaje arbitrario. |
| ¿Podemos eliminar respaldos externos? | No es recomendable; se necesitan copias diarias y recuperación para reducir pérdida de datos. |
| ¿El presupuesto es definitivo? | No. Es estimación académica; debe validarse con cotizaciones, impuestos y alcance. |

## 5. Acuerdos que se deben buscar
Confirmar alcance y exclusiones; concurrencia y disponibilidad; reglas y datos suministrados por la entidad; pruebas de aceptación; responsables; observaciones para B5 y cambios para B7.

## 6. Anexo
Conservar `SGA_G3_P2_B4_Presentacion_Tecnica.pptx` junto a este guion.
