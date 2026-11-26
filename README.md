# Propuesta AI SRE — Monitoreo e investigación de incidentes en Kubernetes

**Para:** Revisión técnica — [Banco]
**Alcance:** 9 clusters (OpenShift + EKS)
**Estado:** Propuesta en evaluación — nada instalado aún

---

## Qué es esta propuesta

Desplegar un **agente AI de operaciones SRE** que:

1. **Agrupa** las alertas duplicadas de los 9 clusters en incidentes únicos.
2. **Investiga** cada incidente automáticamente — logs, métricas, eventos, cambios de configuración.
3. **Informa** causa raíz, blast radius y acción sugerida por los canales del equipo (Teams/Slack, guardia, tickets).
4. **Recuerda** — un mismo problema no se investiga dos veces.

En una frase: *el equipo de guardia deja de reconstruir qué pasó a mano, y arranca desde un diagnóstico.*

## Cómo revisar este repo

| # | Documento | Qué cubre |
|---|-----------|-----------|
| 1 | [`docs/propuesta.md`](docs/propuesta.md) | Propuesta completa: solución, plataformas, seguridad, plan piloto |
| 2 | [`docs/canales-alertas.md`](docs/canales-alertas.md) | Canales de salida disponibles y routing |
| 3 | [`install/README.md`](install/README.md) | Proceso de instalación multi-cluster paso a paso |
| 4 | [`install/openshift/values.yaml`](install/openshift/values.yaml) | Config de ejemplo para clusters OpenShift |
| 5 | [`install/eks/values.yaml`](install/eks/values.yaml) | Config de ejemplo para clusters EKS |
| 6 | [`install/multi-cluster.md`](install/multi-cluster.md) | Rollout a los 9 clusters + checklist de verificación |

<details>
<summary><b>1 — docs/propuesta.md</b> · Propuesta técnica completa (empezar por acá)</summary>

Recorre: situación actual de la operación → arquitectura de la solución → compatibilidad OpenShift/EKS → garantías de seguridad y opciones de despliegue → licenciamiento → plan piloto con criterios de aceptación medibles:

```markdown
### Criterios de aceptación del piloto
- [ ] Alertas de ambos clusters del piloto llegan agrupadas al canal definido
- [ ] Causa raíz con evidencia en ≥80% de incidentes de prueba
      (nodo caído, pod CrashLoop, disco lleno)
- [ ] Ningún dato sensible sale del perímetro definido en la opción elegida
- [ ] Audit trail verificable de cada investigación
- [ ] MTTR de diagnóstico medido vs baseline previo
```

</details>

<details>
<summary><b>2 — docs/canales-alertas.md</b> · A dónde dispara el agente (sinks y routing)</summary>

Catálogo completo de canales (Teams/Slack, PagerDuty/Opsgenie, ServiceNow/Jira, webhook/Kafka) con el formato real de configuración y las reglas de routing:

```yaml
sinksConfig:
  - teams_sink:
      name: teams_sre
      webhook_url: "REPLACE_TEAMS_WEBHOOK_URL"
  - pagerduty_sink:
      name: pagerduty_guardia
      api_key: "REPLACE_PD_INTEGRATION_KEY"
  - webhook_sink:
      name: webhook_interno
      url: "https://REPLACE_INTERNO/webhooks/robusta"
```

Incluye routing por severidad (critical → guardia + chat, warning → chat), por namespace/equipo, por horario de guardia, silencing y agrupación en threads.

</details>

<details>
<summary><b>3 — install/README.md</b> · Proceso de instalación (repetible por cluster)</summary>

Prerrequisitos por plataforma, los 6 pasos de instalación y el checklist de verificación que se ejecuta **antes de pasar al siguiente cluster**:

```bash
helm repo add robusta https://robusta-charts.storage.googleapis.com
helm repo update

helm install robusta robusta/robusta \
  -n robusta --create-namespace \
  -f generated_values.yaml \
  --set clusterName=<NOMBRE-UNICO-DEL-CLUSTER>
```

```markdown
## Checklist de verificación por cluster
- [ ] kubectl get pods -n robusta — todos en Running
- [ ] El cluster aparece en la UI con el nombre correcto
- [ ] Una alerta de prueba llega agrupada al canal
- [ ] HolmesGPT entrega causa raíz con evidencia
- [ ] En OCP: oc get scc | grep robusta — SCC baseline creado
- [ ] Ningún pod corriendo con privilegios (read-only por defecto)
```

</details>

<details>
<summary><b>4 — install/openshift/values.yaml</b> · Config de ejemplo para OpenShift</summary>

Los values específicos de OCP: el bloque OpenShift con SCC baseline (sin privileged) y la conexión a `openshift-monitoring`:

```yaml
openshift:
  enabled: true
  createScc: true          # baseline SCC; suficiente para HolmesGPT

enablePrometheusStack: false   # el banco ya tiene monitoring propio

globalConfig:
  prometheus_url: "https://REPLACE_PROM_HOST"   # oc get routes -n openshift-monitoring prometheus-k8s ...
  alertmanager_url: "https://REPLACE_AM_HOST"   # oc get routes -n openshift-monitoring alertmanager-main ...
```

</details>

<details>
<summary><b>5 — install/eks/values.yaml</b> · Config de ejemplo para EKS (AWS)</summary>

Los values para EKS: conexión al Prometheus existente (in-cluster, AWS Managed Prometheus o CloudWatch) y el toolset AWS opcional para investigar recursos de AWS:

```yaml
enablePrometheusStack: false   # asumir Prometheus existente

globalConfig:
  prometheus_url: "REPLACE_PROM_URL"    # o AWS Managed Prometheus (AMP)
  alertmanager_url: "REPLACE_AM_URL"

# Toolset AWS (opcional, recomendado en EKS)
# holmes:
#   toolsets:
#     aws/core:
#       enabled: true
```

</details>

<details>
<summary><b>6 — install/multi-cluster.md</b> · Rollout a los 9 clusters</summary>

El modelo de flota: una cuenta central, un solo archivo de valores compartido, `clusterName` único por cluster, y la secuencia piloto → rollout → operación:

```markdown
| # | clusterName | Plataforma | Prometheus        | Estado |
|---|-------------|------------|-------------------|--------|
| 1 | REPLACE     | OCP        | openshift-monitoring | ⬜ |
| 2 | REPLACE     | OCP        | openshift-monitoring | ⬜ |
| … | …           | …          | …                 | ⬜ |
| 9 | REPLACE     | EKS        | REPLACE           | ⬜ |

Fase 1 — Piloto: 1 OCP + 1 EKS → medir MTTD/MTTR vs baseline
Fase 2 — Rollout: un cluster por vez, checklist completo c/u
Fase 3 — Operación: cada cluster EKS nuevo = helm install (5 min)
```

</details>

## Stack propuesto

| Componente | Qué es | Licencia |
|------------|--------|----------|
| **HolmesGPT** | Motor de investigación AI | Open source — **MIT, proyecto sandbox de la CNCF** |
| **Robusta Platform** | Agrupación, triage, UI, memoria de incidentes | Comercial (SaaS / VPC / self-hosted) |

## Seguridad, en una tabla

| Garantía | Detalle |
|----------|---------|
| Read-only por defecto | El agente no modifica el entorno; remediación automática es opt-in |
| Audit trail | Toda query, log y conclusión queda registrada y reproducible |
| SOC 2 | Reporte disponible bajo NDA |
| Datos | Opción self-hosted + LLM propio: **ningún dato sale de la institución** |
| SCC OpenShift | Baseline SCC únicamente — sin permisos privilegiados |

## Próximos pasos

1. Revisión de esta propuesta por el equipo técnico y de seguridad
2. Piloto de 4 semanas: 1 cluster OpenShift + 1 EKS, con criterios de éxito medibles (§8 de la propuesta)
3. Evaluación de resultados y decisión de rollout
