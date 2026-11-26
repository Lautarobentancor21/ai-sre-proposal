# Propuesta técnica — Plataforma AI SRE para Kubernetes

**Para:** [Banco] — Revisión técnica y de seguridad
**Versión:** 1.0 (para evaluación)
**Alcance:** 9 clusters Kubernetes (OpenShift + EKS)

---

## 1. Resumen ejecutivo

La operación de 9 clusters Kubernetes con equipos de guardia acotados enfrenta un patrón conocido: las alertas llegan, pero sin contexto. Miles de notificaciones al mes corresponden a pocos problemas reales, y diagnosticar cada uno exige reconstruir manualmente logs, métricas, eventos y cambios recientes. El resultado es un MTTR dominado por investigación, y dependencia operacional de pocas personas.

Se propone desplegar un **agente AI SRE** sobre toda la flota: un agente liviano por cluster (Helm) que agrupa alertas duplicadas, investiga cada incidente con contexto completo y entrega **causa raíz, evidencia y acción sugerida** por los canales que el equipo ya usa (Teams/Slack, guardia, tickets). El motor de investigación es **HolmesGPT, open source (MIT) y proyecto sandbox de la CNCF**; la plataforma de agrupación y triage es Robusta.

---

## 2. Situación actual y desafío

| Aspecto | Situación observada |
|---------|---------------------|
| Detección | Prometheus/AlertManager generan alertas correctas pero sin contexto ni agrupación |
| Diagnóstico | Manual: cada incidente requiere reconstruir el relato a mano |
| Ruido | Alertas derivadas de un mismo problema saturan los canales de guardia |
| Conocimiento | Cada investigación vive en la persona que la hizo |
| Crecimiento | La flota crece (EKS a futuro) sin que el volumen de alertas se traduzca en más capacidad de respuesta |

---

## 3. Solución propuesta

### 3.1 Arquitectura

```
┌─ Cluster OpenShift / EKS ───────────────────┐
│  Agente AI SRE (Helm chart)                  │
│  ├── Runner (enriquecimiento de alertas)     │
│  ├── HolmesGPT (investigación AI)            │
│  └── Kubewatch (eventos de Kubernetes)       │
│  Lee: Prometheus, AlertManager, logs, pods   │
└──────────────┬──────────────────────────────┘
               │ webhook saliente (TLS)
┌──────────────▼──────────────────────────────┐
│  Plataforma central                          │
│  ├── Agrupación de alertas en incidentes     │
│  ├── Investigación AI con memoria            │
│  ├── UI: triage, timeline, evidencia         │
│  └── Sinks: Teams/Slack · guardia · tickets  │
└─────────────────────────────────────────────┘
```

- **Un agente por cluster**, todos reportando a una sola plataforma central con vista unificada de la flota.
- La plataforma central puede alojarse como SaaS, en VPC propia, o **self-hosted dentro de la infraestructura del banco** (ver §5).

### 3.2 Flujo operativo

1. Alerta disparada por Prometheus/AlertManager (o cualquier fuente existente).
2. Agrupación automática: 40 alertas derivadas de un nodo caído = **1 incidente**.
3. Investigación automática: logs, eventos, métricas, cambios de configuración recientes.
4. Entrega por canal: causa raíz, blast radius, acción sugerida, con la evidencia adjunta.
5. Escalado a guardia solo cuando corresponde; el on-call arranca desde un diagnóstico.
6. Los resultados quedan memorizados — el mismo problema no se investiga dos veces.

### 3.3 Canales de entrega

Detalle completo en [`canales-alertas.md`](canales-alertas.md). Resumen:

| Grupo | Canales | Uso |
|-------|---------|-----|
| Chat de equipo | MS Teams, Slack | Operación diaria, respuestas del agente |
| Guardia | PagerDuty, Opsgenie | Solo críticos que escalan a humano |
| Tickets | ServiceNow, Jira | Incidentes con diagnóstico incluido |
| Integración | Webhook, Kafka | Conexión con sistemas internos |

Routing configurable por severidad, namespace/equipo, horario de guardia, con silencing y agrupación en threads.

---

## 4. Compatibilidad de plataformas

Ambas plataformas del banco tienen soporte oficial y documentado.

### 4.1 OpenShift (OCP)

| Requisito | Detalle |
|-----------|---------|
| Configuración | `openshift.enabled: true`, `createScc: true` |
| Permisos | **Baseline SCC únicamente** — suficiente para todas las investigaciones; sin permisos privilegiados |
| Prometheus/AlertManager | Rutas de `openshift-monitoring` (config de ejemplo incluida en `install/openshift/values.yaml`) |
| Restricción | Namespace dedicado — no el proyecto default |

### 4.2 EKS (AWS)

| Requisito | Detalle |
|-----------|---------|
| Configuración | Instalación estándar Helm (config de ejemplo en `install/eks/values.yaml`) |
| Fuentes de métricas | Prometheus in-cluster, AWS Managed Prometheus (AMP), CloudWatch |
| Escalabilidad | Cada cluster EKS nuevo es un `helm install` de minutos — mismo mecanismo |

### 4.3 Flota multi-cluster

- Una sola cuenta/plataforma para los 9 clusters, vista unificada.
- Un único archivo de configuración compartido (protegido como secreto).
- Proceso de rollout y verificación por cluster en [`install/multi-cluster.md`](install/multi-cluster.md).

---

## 5. Seguridad y cumplimiento

| Garantía | Detalle |
|----------|---------|
| **Read-only por defecto** | Enforcement vía IAM/RBAC — el agente no modifica el entorno; la remediación automática es opt-in explícito |
| **Audit trail** | Toda query, log y conclusión queda registrada y es reproducible — verificable por auditoría |
| **SOC 2** | Controles auditados independientemente; reporte disponible bajo NDA |
| **Residencia de datos** | Opción **self-hosted con LLM propio**: los datos nunca salen de la infraestructura del banco; los datos del cliente nunca se usan para entrenar modelos |
| **Open source** | El motor de investigación (HolmesGPT) es MIT/CNCF — sin lock-in sobre la pieza central |

### Opciones de despliegue

| Opción | Datos | LLM | Apta para |
|--------|-------|-----|-----------|
| SaaS (regiones US/EU/APAC) | Viajan a infra del proveedor | Proveedor o propio | Evaluación rápida, equipos sin restricción de residencia |
| VPC dedicada | Infra propia en cloud | Definible | Requisitos intermedios |
| **Self-hosted** | Nunca salen del banco | Propio (Bring-your-own-key) | Requisitos regulatorios / air-gapped |

---

## 6. Licenciamiento

- La plataforma es comercial, con licenciamiento **por cotización** según alcance (9 clusters, opción de despliegue, soporte).
- Referencia pública de mercado: listado en AWS Marketplace de USD 30.000 / 12 meses (contrato de 1 año) — el precio final se cotiza según alcance.
- Existe tier gratuito y prueba de 14 días para evaluación técnica previa.
- El motor de investigación es open source: la pieza de IA no queda atada a la plataforma comercial.

---

## 7. Contexto de mercado (referencia)

Para una evaluación con alternativas: el enfoque propuesto se diferencia de suites de observabilidad tradicionales (Datadog, Dynatrace, New Relic) en que estas monitorean y alertan, pero **no investigan**: la causa raíz sigue siendo trabajo humano. La alternativa DIY (LLM + scripts propios) investiga cada alerta de forma aislada, sin agrupación ni memoria, con costos de tokens que escalan con el volumen de alertas en lugar de con los incidentes reales.

---

## 8. Plan de evaluación (piloto)

| Fase | Duración | Entregable |
|------|----------|------------|
| **Piloto** | 4 semanas | 1 cluster OpenShift + 1 cluster EKS con agente instalado y medición vs baseline |
| **Evaluación** | 1 semana | Reporte de resultados vs criterios de aceptación |
| **Rollout** | 2-4 semanas | Clusters restantes, misma plantilla, un cluster por vez con verificación |
| **Operación** | Continuo | Cada cluster nuevo (EKS a futuro) = instalación de minutos |

### Criterios de aceptación del piloto

- [ ] Alertas de ambos clusters del piloto llegan agrupadas al canal definido
- [ ] Causa raíz con evidencia en ≥80% de incidentes de prueba (nodo caído, pod CrashLoop, disco lleno)
- [ ] Ningún dato sensible sale del perímetro definido en la opción de despliegue elegida
- [ ] Audit trail verificable de cada investigación
- [ ] MTTR de diagnóstico medido vs baseline previo

---

## 9. Próximos pasos

| Paso | Responsable | Requisito |
|------|-------------|-----------|
| Revisión de esta propuesta | Banco — técnico + seguridad | — |
| Acceso de lectura a 2 clusters del piloto | Banco | Lectura únicamente |
| Aprobación SCC baseline (OpenShift) | Banco — seguridad | Trámite acotado, sin privilegios elevados |
| Cotización formal según opciones elegidas | Proveedor | Alcance definido en esta propuesta |
| Demo en vivo con incidente real simulado | Proveedor | 1 hora |

---

*Documento para evaluación — los detalles de configuración de ejemplo están en [`install/`](install/README.md); el catálogo de canales en [`canales-alertas.md`](canales-alertas.md).*
