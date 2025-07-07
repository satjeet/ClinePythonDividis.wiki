# Resumen Ejecutivo y Entregables del Proyecto Dividis

## Propósito y Alcance

Dividis es una plataforma web gamificada de desarrollo personal, cuyo objetivo es ayudar a los usuarios a progresar en ocho áreas vitales de su vida mediante misiones, herramientas desbloqueables y una experiencia cósmica motivadora. El alcance incluye tanto la solución técnica (backend, frontend, infraestructura) como la experiencia de usuario y la documentación asociada.

## Entregables Principales

- **Aplicación web funcional** con:
  - Sistema de registro, login y autenticación JWT.
  - Dashboard galáctico con barra de experiencia, radar chart y mensajes motivacionales.
  - Módulos de áreas vitales (ver detalle abajo).
  - Herramientas desbloqueables por módulo (habit tracker, diálogos socráticos, gestor de tiempo, etc.).
  - Sistema de misiones diarias/semanales y gamificación.
  - Interacciones sociales básicas (reacciones, galería pública).
  - Diseño mobile-first, accesible y tematizado.

### Detalle de Módulos y Herramientas

| Módulo           | Propósito Principal                                      | Herramienta Destacada                |
|------------------|---------------------------------------------------------|--------------------------------------|
| Salud            | Seguimiento de hábitos y bienestar físico                | Serpiente de Hábitos (Habit Tracker) |
| Personalidad     | Auto-reflexión y desarrollo de identidad                 | Diálogos Socráticos                  |
| Intelecto        | Análisis de creencias y pensamiento crítico              | Simplificador de Creencias, Árboles Lógicos |
| Carrera          | Organización y gestión del tiempo laboral/profesional    | Box Time Manager                     |
| Finanzas         | Planificación y seguimiento financiero                    | Colecciones de Estrategias           |
| Calidad de Vida  | Fomento de gratitud y bienestar general                  | Botón de Agradecimiento              |
| Emocionalidad    | Gestión emocional y mindfulness                          | Timer de Meditación                  |
| Relaciones       | Gestión de vínculos y eventos sociales                   | Calendario de Citas                  |
| Visión General   | Visualización de metas y logros globales                 | Pizarra de Sueños                    |

- Cada módulo se desbloquea al cumplir requisitos de progreso y otorga acceso a su herramienta especializada.
- El usuario avanza secuencialmente, integrando hábitos, reflexiones y logros en cada área.

- **Ambientes y despliegue**
  - Entorno de desarrollo local (Docker Compose).
  - Entorno de producción en Fly.io (URLs públicas).
  - Accesos y usuarios de prueba documentados.



## Criterios de Éxito y Definición de “Hecho”

- Todas las funcionalidades principales operativas y accesibles desde el dashboard.
- Pruebas unitarias y E2E relevantes pasan sin errores críticos.
- Documentación actualizada y accesible para usuarios y desarrolladores.
- Accesibilidad AA y experiencia mobile validadas.
- Entornos de testing y producción funcionales, con usuarios de prueba.


## Expectativas y Límites

- El alcance cubre la entrega de la plataforma, documentación y ambientes funcionales.
- Mejoras, módulos adicionales o integraciones externas quedan fuera salvo acuerdo explícito.
- El equipo se compromete a mantener la documentación y el código alineados hasta la entrega.
