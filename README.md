# Guía de Gestión de Proyectos — OctoAcme

Este repositorio centraliza procesos de gestión de proyectos para que el equipo trabaje con criterios comunes, reduzca dependencias de conocimiento tácito y mejore la ejecución de forma continua 2026.

## Objetivo

Estandarizar cómo se inician, planifican, ejecutan, liberan y mejoran los proyectos en OctoAcme, con documentación versionada y reutilizable.

## Alcance

Aplica a proyectos cross-funcionales de producto, servicios o integraciones.

---

## 1) Visión general de Project Management

Documento base: `docs/octoacme-project-management-overview.md`

### Principios
- Enfoque en valor al cliente
- Entrega iterativa en incrementos pequeños
- Roles y ownership claros
- Decisiones basadas en datos
- Seguridad psicológica para feedback y mejora

### Roles principales
- **Project Manager (PM):** coordinación, cronograma, riesgos y comunicación
- **Product Manager (PdM):** objetivos, priorización y métricas
- **Developers:** implementación, calidad técnica y colaboración
- **QA/Testing:** validación de criterios de aceptación
- **Stakeholders:** input, alineación y aprobaciones

### Artefactos clave
- One-pager / Project Charter
- Roadmap y plan de releases
- Backlog de iteración
- Criterios de aceptación y Definition of Done
- Registro de riesgos
- Retro y acciones de mejora

### Ciclo de vida (alto nivel)
1. Iniciación  
2. Planificación  
3. Ejecución  
4. Release  
5. Cierre y retrospectiva

---

## 2) Iniciación del proyecto

Documento base: `docs/octoacme-project-initiation.md`

### Propósito
Validar necesidad de negocio, alinear stakeholders y autorizar inicio formal.

### Entregables mínimos
- One-pager (problema, objetivo, métricas)
- Lista de stakeholders y plan de comunicación
- Timeline de alto nivel e hitos
- Riesgos iniciales
- Necesidades de recursos

### Gate de decisión (Go/No-Go)
Pasar a planificación cuando:
- métricas de éxito están claras,
- stakeholders alineados en prioridad,
- capacidad del equipo confirmada.

---

## 3) Planificación

Documento base: `docs/octoacme-project-planning.md`

### Propósito
Convertir la iniciativa aprobada en un plan ejecutable.

### Actividades clave
- Kickoff con equipo y stakeholders
- Backlog priorizado con criterios de aceptación
- Estimación (T-shirt sizing / story points)
- Definition of Done (DoD)
- Identificación de dependencias
- Plan de releases e hitos

### Gestión de riesgos y dependencias
- Registro con: ID, impacto, probabilidad, owner, mitigación, estado
- Escalación de dependencias cross-team en sync semanal

---

## 4) Ejecución y seguimiento

Documento base: `docs/octoacme-execution-and-tracking.md`

### Ritmo operativo
- Daily standup (15 min)
- Sync semanal de delivery
- Demo/review por sprint o hito

### Flujo de trabajo recomendado
- Tablero con columnas: Backlog, Ready, In Progress, In Review, QA, Done
- PRs pequeñas (idealmente ≤ 400 líneas)
- PR con issue vinculada + criterios de aceptación
- CI (tests/lint/security) antes de solicitar review
- Mínimo 1 aprobación para merge (según política del equipo)

### Métricas
- Velocidad y burndown
- Métricas de éxito del one-pager
- Dashboards: errores, latencia, uso

### Escalación de bloqueos
1. Triage en equipo
2. Escala PM a Product Lead y equipos dependientes
3. Escala a Sponsor si impacto de negocio es alto

---

## 5) Riesgos y comunicación

Documento base: `docs/octoacme-risks-and-communication.md`

### Gestión de riesgos
Ciclo continuo:
1. Identificar  
2. Evaluar (impacto/probabilidad)  
3. Mitigar  
4. Monitorear semanalmente

### Comunicación con stakeholders
- Definir audiencia y necesidades por grupo
- Actualizaciones periódicas (semanales o por hitos)
- Fuente única de estado (README del proyecto o doc de release)

### Plantillas incluidas
- Estado semanal (progreso, próximos pasos, riesgos, decisiones)
- Comunicación de incidentes (resumen, acciones, ETA, retro blameless)

### Ruta de escalación
Equipo → PM → Product Lead → Sponsor  
(incidentes de seguridad: seguir runbook y notificar Security on-call)

---

## 6) Release y despliegue

Documento base: `docs/octoacme-release-and-deployment.md`

### Tipos de release
- **Patch:** hotfix crítico
- **Minor:** mejoras incrementales
- **Major:** cambios significativos o breaking changes

### Requisitos previos
- Criterios de aceptación completos
- CI y escaneos de seguridad en verde
- Release notes preparadas
- Plan de rollback definido
- Smoke tests listos

### Checklist de despliegue
- Ventana de despliegue confirmada
- Backup/snapshot (si aplica)
- Deploy a staging + smoke tests
- Deploy a producción
- Verificación post-deploy
- Comunicación a stakeholders y soporte

### Fallos e incidentes
- Activar respuesta a incidentes
- Rollback si corresponde
- Análisis de causa raíz + acciones

---

## 7) Retrospectiva y mejora continua

Documento base: `docs/octoacme-retrospective-and-continuous-improvement.md`

### Cuándo
Al cierre de sprint, release, hitos importantes e incidentes.

### Estructura recomendada
- Qué funcionó
- Qué mejorar
- Acciones (owner + fecha)
- Seguimiento de acciones previas

### Buenas prácticas
- Timebox de 45–75 min
- Canal anónimo cuando sea útil
- Priorizar 2–3 acciones para foco real
- Medir impacto y celebrar mejoras

---

## 8) Roles y personas

Documento base: `docs/octoacme-roles-and-personas.md`

Define responsabilidades y objetivos de:
- Developers
- Product Managers
- Project Managers

Se usa para alinear expectativas, escenarios de trabajo y guías por rol.

---

## Plantilla de issue para actualizar procesos

Archivo: `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`

Usar esta plantilla para proponer cambios en la documentación de procesos:
- seleccionar documento a actualizar,
- resumir contenido propuesto,
- explicar justificación,
- (opcional) pegar texto sugerido,
- validar criterios de aceptación.

---

## Flujo recomendado de uso de esta documentación

1. **Inicia** con one-pager y decisión Go/No-Go  
2. **Planifica** backlog, DoD, riesgos y releases  
3. **Ejecuta** con cadencia, PRs de calidad y métricas  
4. **Libera** con checklist y plan de rollback  
5. **Aprende** en retrospectiva y actualiza estos documentos vía issue template  

---

## Resultado esperado

Con este marco, OctoAcme logra:
- ejecución más consistente y predecible,
- mejor visibilidad de riesgos y estado,
- onboarding más rápido,
- menor dependencia de conocimiento individual,
- mejora continua basada en evidencia.
