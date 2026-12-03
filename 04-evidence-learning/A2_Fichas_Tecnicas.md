# A2. Fichas técnicas diligenciadas

> Son especificaciones y metas propuestas; no certifican que los recursos estén comprados o instalados.

## Ficha 1 – Software SIGMAVITAL / SGA
| Campo | Especificación |
|---|---|
| Código / tipo | FT-SW-001 / software web propio |
| Función | Solicitudes, ambulancias TAB/TAM, asignación, personal, seguimiento y reportes |
| Arquitectura | Cliente-servidor modular |
| Usuarios | 120 registrados; 30 concurrentes |
| Sedes | 2 |
| Interfaz | Navegador moderno y diseño adaptable |
| Comunicación | HTTPS TCP 443; API REST/JSON; WebSockets |
| Persistencia | Base de datos relacional centralizada |
| Seguridad | Autenticación, roles, hash de contraseñas, trazabilidad y cifrado en tránsito |
| Rendimiento | Consultas ≤ 3 s; asignación automática ≤ 2 s como objetivos |
| Verificación | Pruebas funcionales, carga con 30 sesiones y medición de tiempos |
| Estado | Diseño propuesto; no se declara implementación ni prueba aprobada |

## Ficha 2 – Servicio VPS y respaldo
| Campo | Especificación |
|---|---|
| Código / tipo | FT-SV-002 / infraestructura en nube |
| Función | Alojar frontend, backend, API, base de datos y monitoreo |
| Tamaño de referencia | 4 vCPU, 8 GB RAM, 250 GB SSD/NVMe |
| Sistema operativo | Ubuntu Server LTS |
| Contenedores | Docker |
| Proxy | NGINX |
| Acceso | IP pública y HTTPS 443 con firewall |
| Respaldo | Diario, mínimo 30 copias, ubicación separada |
| Recuperación | RTO ≤ 4 h; RPO ≤ 24 h |
| Disponibilidad | Meta mensual 99,5 % |
| Verificación | Panel del proveedor, monitoreo y simulacro de restauración |
| Estado | Servicio por contratar; validar capacidad, precio y SLA |

## Ficha 3 – Estación administrativa
| Campo | Especificación |
|---|---|
| Código / tipo | FT-HW-003 / hardware de usuario |
| Cantidad | 2 estaciones de referencia |
| Procesador | 4 núcleos o superior recomendado |
| Memoria | 8 GB RAM mínimo recomendado |
| Almacenamiento | SSD de 256 GB o superior |
| Pantalla | Full HD recomendado |
| Red | Ethernet o Wi-Fi estable |
| Sistema | Sistema operativo con soporte vigente y navegador actualizado |
| Uso | Operación administrativa |
| Verificación | Ficha del fabricante e inspección de equipo |

## Ficha 4 – Conectividad de sedes
| Campo | Especificación |
|---|---|
| Código / tipo | FT-INF-004 / conectividad |
| Cantidad | 2 enlaces, uno por sede |
| Ancho de banda | 20 Mbps de referencia por sede |
| Protocolo | TCP/IP |
| Seguridad | Firewall y Wi-Fi protegido |
| Transporte | HTTPS 443 |
| Continuidad | Procedimiento alterno ante caída |
| Verificación | Velocidad, latencia, pérdida de paquetes y disponibilidad |

## Observaciones
- El tamaño final del servidor se confirma con pruebas de carga.
- GPS físico, dispositivos y planes de datos no están incluidos en esta primera estimación.
- La normativa sectorial debe revisarse con la entidad prestadora; el software no garantiza habilitación sanitaria.
