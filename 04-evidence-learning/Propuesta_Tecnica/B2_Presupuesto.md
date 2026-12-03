# B2. Presupuesto de software y hardware

## 1. Resumen financiero
| Concepto | Valor COP |
|---|---:|
| Costo interno año 1 con IVA estimado de proveedores | $45.993.024 |
| Contingencia por riesgos | $1.872.000 |
| **Costo año 1 con contingencia** | **$47.865.024** |
| Tope Variante B | $70.000.000 |
| **Saldo frente al tope** | **$22.134.976** |

Son estimaciones académicas, no cotizaciones vinculantes ni gastos ejecutados.

## 2. Categorías presupuestales
1. Software y licencias.
2. Hardware.
3. Infraestructura y nube.
4. Conectividad.
5. Implementación y servicios.
6. Gestión, soporte y costos indirectos.

Cada rubro de la hoja de cálculo se clasifica como directo/indirecto y único/recurrente, indica tratamiento estimado de IVA y se vincula a un nodo o componente de arquitectura o se declara excluido.

## 3. Contingencia basada en riesgos
Fórmula: `Valor esperado = Probabilidad × Impacto económico`.

| Riesgo | Probabilidad | Impacto COP | Valor esperado COP |
|---|---:|---:|---:|
| Cambio de tarifa o demora del VPS | 30 % | $2.000.000 | $600.000 |
| Daño o reemplazo de estaciones | 10 % | $4.720.000 | $472.000 |
| Interrupción de internet | 25 % | $600.000 | $150.000 |
| Reproceso de requisitos funcionales | 30 % | $1.000.000 | $300.000 |
| Reproceso de integración | 30 % | $500.000 | $150.000 |
| Falla en restauración de respaldos | 10 % | $2.000.000 | $200.000 |
| **Total** | | | **$1.872.000** |

La suma coincide con B3. Los impactos son reservas de planeación y deben ajustarse con información real.

## 4. IVA, margen y precio
- El modelo aplica IVA de referencia del 19 % a líneas marcadas como gravadas.
- El tratamiento tributario real depende del proveedor y de la operación; confirmar antes de contratar.
- Margen bruto objetivo: 15 %.
- `Precio antes de IVA = costo / (1 - 0,15)`.
- `IVA al cliente = precio antes de IVA × 0,19`, cuando legalmente aplique.

El precio comercial final debe confirmarse con la contraparte y revisarse contablemente. No es oferta aceptada.

## 5. Horizonte 36 meses
El modelo contempla adquisición, servicios recurrentes y renovación VPS. Para Hostinger se considera prepago de 24 meses promocionales en el primer año y 12 meses a tarifa de renovación para completar 36 meses. Confirmar condiciones en compra.

Costo interno estimado a 36 meses con IVA: consultar hoja `Resumen` del Excel. Costo 36 meses más contingencia: **$83.358.916 COP**. El tope de $70 millones aplica al año 1, no al acumulado de 36 meses.

## 6. Relación con A6
B2 refina A6 y reemplaza la contingencia plana del 10 % por la suma de valores esperados. No sumar ambas reservas.

## 7. Anexo
Conservar `SGA_G3_P2_B2_Presupuesto.xlsx`. Contiene hojas `Presupuesto`, `Riesgos`, `Resumen` y `Supuestos`, con fórmulas para cantidades, subtotales, impuestos, contingencia y precio de venta.
