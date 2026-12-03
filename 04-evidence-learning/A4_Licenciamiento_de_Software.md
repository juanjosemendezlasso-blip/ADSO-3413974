# A4. Dimensionamiento de licencias

## Supuestos
Variante B: 120 usuarios registrados, 30 concurrentes y 2 sedes. La selección es candidata y debe contrastarse con la arquitectura y el repositorio real.

## Componentes
| Componente | Licencia / modelo | Cantidad calculada | Costo estimado | Obligaciones |
|---|---|---|---|---|
| Ubuntu Server LTS | Software libre; sin tarifa por usuario | 1 instancia VPS | $0 licencia; soporte opcional no incluido | Revisar licencias de paquetes |
| PostgreSQL | PostgreSQL License permisiva | 1 instancia | $0 | Conservar avisos aplicables |
| Docker Engine | Modalidad/condiciones según producto | 1 host inicial | $0 estimado para opción comunitaria, sujeto a términos vigentes | Confirmar uso comercial y términos |
| Laravel | MIT | 1 aplicación backend | $0 | Mantener avisos de licencia |
| React | MIT | 1 aplicación frontend | $0 | Mantener avisos de licencia |
| NGINX | Open Source 2-clause BSD o edición comercial | 1 instancia | $0 para edición open source | Confirmar edición usada |
| Prometheus / Grafana OSS | Licencias open source según componentes | 1 conjunto | $0 para ediciones OSS seleccionadas | Revisar plugins y versión |

## Fórmula de cantidad
- Licencias nominales, si un proveedor cobra por usuario: 120.
- Licencias concurrentes, si el proveedor cobra por sesión simultánea: 30.
- Instancias de servidor de referencia: 1.
- Sedes: 2.

No se debe aplicar cobro por usuario a productos cuyo modelo sea por instancia o por núcleo.

## Dependencias candidatas
| Dependencia | Licencia reportada habitualmente | Uso |
|---|---|---|
| Socket.IO | MIT | Tiempo real |
| Axios | MIT | Solicitudes HTTP |
| Bootstrap | MIT | Componentes UI |
| Laravel | MIT | Backend |
| React | MIT | Frontend |

Verificar versiones y archivos LICENSE contra `package.json`, `composer.lock` y dependencias transitivas. No afirmar que una dependencia está instalada si no aparece en el repositorio.

## Licencia propuesta para SIGMAVITAL
Se propone licencia propietaria de uso para la entidad contratante, con condiciones de acceso, modificación, mantenimiento, distribución y titularidad definidas por escrito. Está condicionada a acuerdos de autoría del equipo y a la cesión o autorización de derechos que legalmente corresponda.

## Riesgos
Licencias copyleft, cambios de tarifas, plugins con condiciones especiales y dependencias transitivas requieren revisión antes de producción.
