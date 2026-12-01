---
title: Inicio
nav_order: 0
---

# Registro de Decisiones de Arquitectura — Sistema PADI

Este directorio contiene los Registros de Decisiones de Arquitectura (ADRs) del sistema de evaluación pedagógica desarrollado para Fundación PADI como trabajo profesional.

Cada ADR documenta una decisión de diseño significativa: el contexto que la motivó, la decisión tomada, las alternativas descartadas y las consecuencias observadas o esperadas.

---

## Índice de ADRs

| Número | Título | Estado | Año |
|---|---|---|---|
| [ADR-0001](0001-arquitectura-en-capas-backend.md) | Arquitectura en Capas para el Backend | Aceptado | 2025 |
| [ADR-0002](0002-firebase-cloud-functions-backend.md) | Firebase Cloud Functions como Plataforma de Despliegue del Backend | Aceptado | 2025 |
| [ADR-0003](0003-postgresql-como-base-de-datos.md) | PostgreSQL como Sistema de Gestión de Base de Datos | Aceptado | 2025 |
| [ADR-0004](0004-supabase-como-proveedor-de-autenticacion.md) | Supabase como Proveedor de Autenticación | Aceptado | 2025 |
| [ADR-0005](0005-prisma-como-orm.md) | Prisma como ORM para el Acceso a Datos | Aceptado | 2025 |
| [ADR-0006](0006-control-de-acceso-basado-en-roles.md) | Control de Acceso Basado en Roles (RBAC) | Aceptado | 2026 |
| [ADR-0007](0007-react-typescript-frontend.md) | React con TypeScript como Framework de Frontend | Aceptado | 2025 |
| [ADR-0008](0008-tanstack-query-gestion-estado-servidor.md) | TanStack React Query para la Gestión del Estado del Servidor | Aceptado | 2025 |
| [ADR-0009](0009-inicializacion-lazy-clientes-externos.md) | Inicialización Lazy de Clientes Externos en Entorno Serverless | Aceptado | 2025 |
| [ADR-0010](0010-formato-de-respuesta-unificado-api.md) | Formato de Respuesta Unificado en la API REST | Aceptado | 2025 |
| [ADR-0011](0011-pruebas-de-contrato-frontend-backend.md) | Pruebas de Contrato entre Frontend y Backend | Aceptado | 2026 |
| [ADR-0012](0012-gestion-de-secretos-google-cloud.md) | Gestión de Secretos con Google Cloud Secret Manager | Aceptado | 2026 |
| [ADR-0013](0013-endurecimiento-capa-http.md) | Endurecimiento de la Capa HTTP (Helmet, CORS y Rate Limiting) | Aceptado | 2026 |
| [ADR-0014](0014-manejo-diferenciado-errores-http.md) | Manejo Diferenciado de Errores HTTP (403 vs 500) | Aceptado | 2026 |
| [ADR-0015](0015-proteccion-idor-endpoints-estadisticas-aula.md) | Protección IDOR en Endpoints de Estadísticas por Aula | Aceptado | 2026 | 
| [ADR-0016](0016-generacion-de-reportes-pdf-en-el-cliente.md) | Generación de reportes PDF en el cliente con @react-pdf/renderer | Aceptado | 2026 |
| [ADR-0017](0017-identificador-interno-en-el-campo-dni.md) | Identificador interno del colegio en el campo DNI del alumno | Aceptado | 2026 | 
| [ADR-0018](0018-minimo-de-aprobacion-por-pauta-en-datos.md) | Mínimo de aprobación por pauta como dato de la pregunta | Aceptado | 2026 |
| [ADR-0019](0019-baja-de-usuarios-consistente.md) | Baja de usuarios consistente entre Supabase Auth y la base de la aplicación | Aceptado | 2026 |
| [ADR-0020](0020-preguntas-para-el-evaluador.md) | Preguntas para el evaluador como datos de la evaluación | Aceptado | 2026 |
| [ADR-0021](0021-una-evaluacion-por-etapa.md) | Una evaluación por etapa: tipo según la época del año y continuar la existente | Aceptado | 2026 |
| [ADR-0023](0023-cierre-de-evaluacion-sin-completar.md) | Cierre de una evaluación sin completar: motivo como marca, no como estado | Aceptado | 2026 |

---

## Formato de los ADRs

Todos los ADRs incluyen las siguientes secciones:

- **Contexto:** Descripción del problema o necesidad que motivó la decisión, incluyendo las restricciones y requisitos relevantes.
- **Decisión:** La decisión tomada, descrita de forma clara y precisa.
- **Alternativas consideradas:** Las opciones evaluadas y descartadas, con justificación.
- **Consecuencias:** Resultados positivos y negativos/compromisos (trade-offs) de la decisión adoptada.
