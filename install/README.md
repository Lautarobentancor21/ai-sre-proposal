# Instalación — agente Robusta por cluster

Proceso repetible para cada uno de los 9 clusters. Un solo chart de Helm; solo cambian los values según plataforma (OCP vs EKS) y el `clusterName`.

## Prerrequisitos

| Requisito | OCP | EKS |
|-----------|-----|-----|
| Helm ≥ 3 | ✓ | ✓ |
| kubectl con acceso al cluster | ✓ (namespace dedicado, **no** el default) | ✓ |
| Prometheus + AlertManager accesibles | Rutas de `openshift-monitoring` | In-cluster, AMP o CloudWatch |
| Cuenta Robusta (genera `generated_values.yaml`) | [platform.robusta.dev](https://platform.robusta.dev/signup) | ídem |
| Aprobación SCC baseline | Sí — trámite de seguridad OCP | No aplica |

## Pasos generales (todos los clusters)

1. **Signup** en platform.robusta.dev → el wizard genera tu `generated_values.yaml` (contiene secretos: guárdalo fuera de git).
2. **Copiar** el values template de este repo según plataforma:
   - OpenShift → `install/openshift/values.yaml`
   - EKS → `install/eks/values.yaml`
3. **Completar** los placeholders `REPLACE_*` con los valores del wizard y del cluster.
4. **Instalar** con `clusterName` único:

   ```bash
   helm repo add robusta https://robusta-charts.storage.googleapis.com
   helm repo update

   helm install robusta robusta/robusta \
     -n robusta --create-namespace \
     -f generated_values.yaml \
     --set clusterName=<NOMBRE-UNICO-DEL-CLUSTER>
   ```

5. **Verificar** (ver checklist abajo).
6. **Repetir** para el siguiente cluster reusando el mismo `generated_values.yaml` — solo cambia `--set clusterName=`.

> La guía completa de valores reales está en la [documentación oficial](https://docs.robusta.dev/master/setup-robusta/installation/index.html).
> OpenShift: https://docs.robusta.dev/master/setup-robusta/openshift.html
> Multi-cluster: https://docs.robusta.dev/master/setup-robusta/multi-cluster.html

## Checklist de verificación por cluster

- [ ] `kubectl get pods -n robusta` — todos en `Running`
- [ ] El cluster aparece en la UI de Robusta con el nombre correcto
- [ ] Una alerta de prueba (p.ej. pod en `CrashLoopBackOff`) llega a Slack/Teams **agrupada**
- [ ] HolmesGPT entrega causa raíz con evidencia en la alerta de prueba
- [ ] En OCP: `oc get scc | grep robusta` — SCC baseline creado
- [ ] En OCP: no hay pods en estado `Pending` por violación de SCC
- [ ] Ningún pod corriendo con privilegios (read-only por defecto)
- [ ] Audit trail visible en la UI para la investigación de prueba

## Rollback

```bash
helm uninstall robusta -n robusta
# OCP: el SCC creado se puede eliminar después de confirmar el uninstall
# oc delete scc <nombre-del-scc-de-robusta>
```
