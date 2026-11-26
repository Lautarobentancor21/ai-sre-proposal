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

| Documento | Qué cubre |
|-----------|-----------|
| [`docs/propuesta.md`](docs/propuesta.md) | Propuesta completa: solución, plataformas, seguridad, plan piloto |
| [`docs/canales-alertas.md`](docs/canales-alertas.md) | Canales de salida disponibles y routing (Teams, PagerDuty, ServiceNow, etc.) |
| [`install/README.md`](install/README.md) | Proceso de instalación multi-cluster paso a paso |
| [`install/openshift/values.yaml`](install/openshift/values.yaml) | Config de ejemplo para clusters OpenShift |
| [`install/eks/values.yaml`](install/eks/values.yaml) | Config de ejemplo para clusters EKS |
| [`install/multi-cluster.md`](install/multi-cluster.md) | Rollout a los 9 clusters + checklist de verificación |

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
