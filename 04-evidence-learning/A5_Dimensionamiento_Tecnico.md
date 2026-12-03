# A5. Estimación de condiciones técnicas

| Parámetro | Objetivo | Fórmula o supuesto | Verificación |
|---|---:|---|---|
| Usuarios registrados | 120 | Variante B | Conteo de cuentas |
| Usuarios concurrentes | 30 | Variante B | Prueba de carga |
| Solicitudes promedio | 1 req/s | 30 × 2 solicitudes/min ÷ 60 | Prueba de carga |
| Tasa de diseño | 1,5 req/s | 1 req/s × 1,5 de margen | Prueba de carga |
| Almacenamiento | 100 GB mínimo; 250 GB recomendado | SRS: 100 GB mínimo; reservar crecimiento | Monitoreo de disco |
| Ancho de banda | 20 Mbps por sede | 30 × 0,5 Mbps × 1,3 = 19,5 Mbps; redondeo | Medición de velocidad y latencia |
| Disponibilidad | 99,5 % mensual | Variante B | Monitoreo mensual |
| Indisponibilidad permitida | 216 min/mes de 30 días | 30 × 24 × 60 × 0,005 | Reporte de disponibilidad |
| Consulta | ≤ 3 s | Objetivo del SRS | Pruebas de rendimiento |
| Asignación automática | ≤ 2 s | Objetivo del SRS | Prueba funcional y carga |
| RPO | ≤ 24 h | SRS | Simulacro de restauración |
| RTO | ≤ 4 h | SRS | Simulacro de recuperación |

## Almacenamiento
Supuesto: 2 GB de crecimiento mensual. Año 1 = 2 × 12 = 24 GB. Con 20 % de reserva: 28,8 GB. Se recomienda reservar 100 GB útiles como mínimo y 250 GB para sistema, base de datos, logs y crecimiento. El almacenamiento externo de respaldos se dimensiona aparte.

## Arquitectura de referencia
Frontend web, backend REST, base de datos relacional centralizada, WebSockets, VPS Ubuntu, Docker, NGINX, HTTPS 443, monitoreo Prometheus/Grafana y respaldos externos diarios.

## Límites
Es una estimación inicial, no una prueba de capacidad. Ajustar con mediciones reales de consultas, volumen, concurrencia y módulos. No incluye GPS físico ni aplicación móvil nativa.
