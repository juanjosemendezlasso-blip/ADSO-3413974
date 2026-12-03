# B1. Análisis comparativo de proveedores

**Fecha de referencia:** 2–3 de diciembre de 2026. **Moneda:** COP. TRM académica: $4.000 COP/USD.

## 1. Categoría: VPS / alojamiento

| Alternativa | Especificación publicada de referencia | Precio utilizado |
|---|---|---:|
| Hostinger KVM 8 | 8 vCPU, 32 GB RAM, 400 GB NVMe | $77.900/mes promocional 24 meses; renovación $168.900/mes |
| DigitalOcean Basic | 8 vCPU, 16 GB RAM, 320 GB SSD, 6 TB transferencia | USD 96/mes = $384.000 COP |
| Vultr High Performance | 8 vCPU, 16 GB RAM, 350 GB almacenamiento | USD 96/mes = $384.000 COP |

Hostinger reporta respaldo semanal en el plan consultado; se requiere respaldo externo diario y retención de 30 copias para cumplir el objetivo del SRS.

### Criterios ponderados
| Criterio | Peso |
|---|---:|
| CPU y memoria | 25 % |
| Almacenamiento | 20 % |
| Costo total | 25 % |
| Respaldo y recuperación | 15 % |
| Escalabilidad y operación | 15 % |
| **Total** | **100 %** |

Puntajes preliminares: Hostinger 93/100; DigitalOcean 84/100; Vultr 80/100. Son valoraciones académicas basadas en las fichas públicas consultadas, no una certificación independiente.

### TCO a 36 meses
- Hostinger: 24 × $77.900 + 12 × $168.900 = **$3.896.400 COP**.
- DigitalOcean: 36 × USD 96 × $4.000 = **$13.824.000 COP**.
- Vultr: 36 × USD 96 × $4.000 = **$13.824.000 COP**.

**Recomendación:** Hostinger KVM 8 por capacidad y precio publicado, condicionado a confirmar renovación, región, SLA, impuestos y prepago; contratar respaldo externo diario.  
**Mejor descartada:** DigitalOcean Basic, por mayor costo de referencia; podría ser preferible si región, ecosistema o soporte justifican la diferencia.

## 2. Categoría: estaciones de trabajo

Se comparan dos estaciones para operación administrativa.

| Alternativa | Especificación | Precio unitario | Total por 2 |
|---|---|---:|---:|
| HP All-in-One 22-DD0545LA | Ryzen 3 3250U, 8 GB RAM, SSD 256 GB, 21,5” FHD | $1.755.000 | $3.510.000 |
| Dell OptiPlex 5080 | Core i5 10.ª gen, 8 GB RAM, SSD 256 GB, monitor y periféricos | $1.850.000 | $3.700.000 |
| Lenovo ThinkCentre Neo 50q Gen 5 | Core i5-210H, 8 núcleos/12 hilos, 8 GB DDR5, NVMe 256 GB, monitor 23,8” | $2.360.000 | $4.720.000 |

### Criterios ponderados
| Criterio | Peso |
|---|---:|
| Procesador y capacidad | 25 % |
| RAM y expansión | 20 % |
| Almacenamiento | 15 % |
| Pantalla y periféricos | 15 % |
| Precio y soporte | 25 % |
| **Total** | **100 %** |

Puntajes preliminares: HP 82; Dell 80; Lenovo 91.

### TCO a 36 meses
Solo se compara adquisición de dos unidades, porque no hay datos homogéneos y verificables de consumo, mantenimiento y reparaciones:
- HP: **$3.510.000 COP**.
- Dell: **$3.700.000 COP**.
- Lenovo: **$4.720.000 COP**.

**Recomendación:** Lenovo por capacidad de procesador y conjunto de pantalla/periféricos. **Mejor descartada:** HP por menor precio; puede ser suficiente para tareas administrativas. El equipo Dell con Windows 10 requiere verificar actualización a sistema operativo con soporte vigente; el soporte estándar de Windows 10 terminó el 14 de octubre de 2025.

## 3. Fuentes y limitaciones
- Hostinger: https://www.hostinger.com/co/vps-servidor-web
- DigitalOcean: https://www.digitalocean.com/pricing/droplets
- Vultr: https://www.vultr.com/pricing/
- Las fichas comerciales de hardware deben conservarse como capturas fechadas o cotizaciones en `EVIDENCIAS/`.
- Precios dinámicos, sujetos a promoción, impuestos, inventario, renovación y región.

## 4. Decisión
Confirmar por cotización formal que la alternativa cumple 30 usuarios concurrentes, almacenamiento, respaldo diario, retención de 30 copias, RTO 4 h, RPO 24 h y objetivo de disponibilidad 99,5 %.
