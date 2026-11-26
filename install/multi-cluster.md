# Rollout multi-cluster — 9 clusters + EKS a futuro

## Modelo

- **Una sola cuenta Robusta** para todo el banco (es como la UI agrupa los clusters).
- **Un solo `generated_values.yaml`** (con secretos) reusado en todos los installs.
- **Un install por cluster** solo cambia `--set clusterName=<único>` y, si aplica, el template OCP vs EKS.

## Registro de clusters (completar con el inventario real)

| # | clusterName | Plataforma | Versión | Prometheus | Estado |
|---|-------------|-----------|---------|------------|--------|
| 1 | `REPLACE` | OCP | | openshift-monitoring | ⬜ pendiente |
| 2 | `REPLACE` | OCP | | openshift-monitoring | ⬜ pendiente |
| 3 | `REPLACE` | OCP | | openshift-monitoring | ⬜ pendiente |
| 4 | `REPLACE` | OCP | | openshift-monitoring | ⬜ pendiente |
| 5 | `REPLACE` | OCP | | openshift-monitoring | ⬜ pendiente |
| 6 | `REPLACE` | EKS | | REPLACE | ⬜ pendiente |
| 7 | `REPLACE` | EKS | | REPLACE | ⬜ pendiente |
| 8 | `REPLACE` | EKS | | REPLACE | ⬜ pendiente |
| 9 | `REPLACE` | EKS | | REPLACE | ⬜ pendiente |
| — | `eks-futuro-*` | EKS (a futuro) | | AMP/CloudWatch | 🔜 sin iniciar |

## Secuencia recomendada

```
Fase 1 — Piloto (2-4 semanas)
  ├── Cluster OCP #1: install + verificación (install/README.md checklist)
  └── Cluster EKS #1: install + verificación
        └── Medir MTTD/MTTR vs baseline

Fase 2 — Rollout
  ├── Clusters OCP restantes (uno por vez, verificar c/u)
  └── Clusters EKS restantes
        └── Una seam check final: todos los clusters visibles en la UI

Fase 3 — Operación
  └── Cada cluster EKS nuevo = helm install con el mismo values (5 min)
```

**Regla:** un cluster a la vez, checklist completo antes de pasar al siguiente (misma disciplina que un rollout de nodos: nada de aplicar todo junto).

## Comando por cluster (recordatorio)

```bash
# OCP
helm install robusta robusta/robusta -n robusta --create-namespace \
  -f install/openshift/values.yaml \
  -f generated_values.yaml \
  --set clusterName=<NOMBRE>

# EKS
helm install robusta robusta/robusta -n robusta --create-namespace \
  -f install/eks/values.yaml \
  -f generated_values.yaml \
  --set clusterName=<NOMBRE>
```

## Verificación final (seam check)

- [ ] 9/9 clusters visibles en la UI con nombres correctos
- [ ] Alertas de prueba en al menos 1 OCP + 1 EKS llegan agrupadas con causa raíz
- [ ] Ningún cluster con pods `Pending`/`CrashLoop` por issues de SCC/RBAC
- [ ] Audit trail funcionando en todas las investigaciones de prueba
- [ ] Inventario actualizado (tabla de arriba) y `generated_values.yaml` respaldado en gestor de secretos del banco
