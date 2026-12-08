# Proyecto Final de Grado — DAW

## Digitech: Plataforma Web de Reservas y Gestión

Plataforma web para digitalizar la agenda de citas y la gestión de clientes de pequeños negocios de servicios (clínicas de fisioterapia, salones de estética, barberías, centros de nutrición, consultorías…).

- **Autor:** William Alvarado
- **Módulo:** Proyecto Integrado — Desarrollo de Aplicaciones Web (DAW)

### Características previstas

- **Reservas online 24/7:** el cliente consulta la disponibilidad real y reserva sin llamar por teléfono.
- **Gestión multi-rol:** paneles distintos para clientes, empleados y administradores.
- **Propiedad de los datos:** base de datos propia del negocio, sin intermediarios, conforme al RGPD.
- **Despliegue ligero:** contenedores Docker con Nginx como proxy inverso y SSL/TLS con Let's Encrypt.

Stack definido en la Fase 2: React + Vite (frontend), Laravel + Sanctum (API), MySQL, Docker Compose, Nginx y Certbot (Let's Encrypt).

## Fases del proyecto

| Fase | Contenido | Estado | Documentación |
|------|-----------|--------|---------------|
| 1 | Identificación de necesidades, viabilidad, marco legal y ayudas (Kit Digital) | ✅ Entregada | [Fase 1 — Identificación de Necesidades](docs/fase-1-identificacion-de-necesidades/Fase_1_-_Identificación_de_Necesidades.pdf) |
| 2 | Viabilidad técnica, objetivos y recursos, temporalización y presupuesto | ✅ Redactada | [Fase 2 — Viabilidad y Planificación](docs/fase-2-viabilidad-y-planificacion/Fase_2_-_Viabilidad_y_Planificación.pdf) |
| 3 | Diseño detallado (E/R y bocetos), desarrollo frontend y backend, y despliegue con SSL/TLS | ⏳ Pendiente | — |
| 4 | Pruebas de carga, control de accesos por rol, validación y documentación final (plazo: 27 de mayo de 2027) | ⏳ Pendiente | — |

## Estructura del repositorio

```
├── docs/
│   ├── fase-1-identificacion-de-necesidades/
│   └── fase-2-viabilidad-y-planificacion/
└── README.md
```

A medida que avance el proyecto se añadirán aquí la documentación de cada fase y el código fuente.
