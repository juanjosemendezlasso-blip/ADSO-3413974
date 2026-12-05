# G3 – Informe general de integración

## 1. Propósito
La Guía 3 desarrolla la estructuración de una propuesta técnica de servicio de tecnología de información a partir de los requisitos de SIGMAVITAL / SGA. Se divide en especificaciones técnicas y propuesta técnica con validación.

## 2. Contexto
SIGMAVITAL es una aplicación web centralizada para apoyar la gestión de solicitudes de emergencia, ambulancias TAB/TAM, asignación de unidades, personal, seguimiento operativo y reportes.

## 3. Variante B
| Variable | Valor |
|---|---:|
| Usuarios registrados | 120 |
| Usuarios concurrentes | 30 |
| Sedes | 2 |
| Disponibilidad objetivo | 99,5 % mensual |
| Tope año 1 | $70.000.000 COP |

99,5 % de disponibilidad permite aproximadamente 216 minutos de indisponibilidad en un mes de 30 días: 30 × 24 × 60 × 0,005 = 216.

## 4. Relación de productos
- Producto 1 define fichas, referentes, licencias, capacidad y estimación preliminar.
- Producto 2 compara proveedores, consolida presupuesto, presenta arquitectura, cronograma, riesgos, negociación y validación.
- B7 debe reflejar cambios que realmente resulten de B5.

## 5. Diferencias frente al SRS
| Requisito | SRS | Variante B propuesta |
|---|---:|---:|
| Usuarios concurrentes | 20 | 30 |
| Disponibilidad | 97 % | 99,5 % |
| Respaldo | Diario, 30 copias, RTO 4 h, RPO 24 h | Se conserva |

Los valores de Variante B son objetivos de diseño, no resultados de pruebas.

## 6. Coherencia económica
B2 reemplaza la contingencia plana del 10 % de A6 por la suma de valores esperados de los riesgos. No se suman ambas contingencias.

| Concepto | Valor |
|---|---:|
| Costo interno año 1 con IVA estimado | $45.993.024 |
| Contingencia basada en riesgos | $1.872.000 |
| Total año 1 con contingencia | $47.865.024 |
| Tope | $70.000.000 |
| Saldo | $22.134.976 |

Son estimaciones académicas, no cotizaciones ni gastos ejecutados.

## 7. Validación
B5 es una plantilla preliminar. La reunión debe realizarse realmente antes de entregar. Después se completan fecha, rol de contraparte, observaciones recibidas, acuerdos, responsables y evidencia. No inventar firmas ni aprobaciones.

## 8. Lista de control
- [ ] Verificar enlaces, precios y fecha real de consulta.
- [ ] Subir anexos Excel y PowerPoint.
- [ ] Contrastar licencias con el repositorio de código.
- [ ] Realizar la reunión B5 y completar el acta.
- [ ] Actualizar B7 con cambios e impactos acordados.
- [ ] Añadir evidencias reales.
- [ ] Realizar mínimo tres commits por producto en dos días distintos.
- [ ] Preparar explicación oral de cálculos y decisiones.

## 9. Autoría
Se utilizó IA como apoyo de estructura y redacción. El aprendiz debe verificar fuentes, comprender los cálculos y ejecutar las validaciones. No presentar actividades pendientes como realizadas.
