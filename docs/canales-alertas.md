# Canales de alertas (sinks) — a dónde dispara Robusta

> Documento para revisión del banco: catálogo de canales de salida disponibles para enrutar alertas e incidentes, con la configuración recomendada para el piloto.
> Fuente: catálogo oficial de sinks de Robusta — https://docs.robusta.dev/master/notification-routing/configuring-sinks.html

---

## Configuración recomendada para el banco (piloto)

| Canal | Rol | Por qué |
|-------|-----|---------|
| **MS Teams** o **Slack** | Canal de operación por equipo | Donde vive el día a día; el agente responde preguntas e incidentes acá |
| **PagerDuty** u **Opsgenie** | Escalado a guardia | Solo incidentes críticos que el AI no resolvió o confirmados por humano |
| **Webhook genérico** | Integración con sistemas internos | Permite conectar SIEM, correo interno, o lo que el banco ya tenga |
| **Robusta UI** | Panel central | Siempre activo — la vista de los 9 clusters |

---

## Catálogo completo de sinks

### Chat de equipos
| Sink | Nota |
|------|------|
| Slack | El más usado por el producto; soporta threads agrupados por incidente |
| Microsoft Teams | Webhook de canal; habitual en bancos |
| Discord | Nota: MAX ya lo usa hoy para alertas internas |
| Mattermost / Rocket.Chat / Zulip | Alternativas self-hosted — coherente con estrategia on-premise del banco |
| Google Chat / Webex / Telegram / Yandex Messenger | Cobertura general |

### On-call y paging
| Sink | Nota |
|------|------|
| PagerDuty | Estándar de guardia; escalado por severidad |
| Opsgenie | Ídem, alternativa Atlassian |
| VictorOps | Legado (Splunk On-Call) |

### ITSM / tickets (muy relevante para un banco)
| Sink | Nota |
|------|------|
| **ServiceNow** | Si el banco usa ServiceNow para incidentes, el agente puede abrir/actualizar tickets con el diagnóstico incluido |
| **Jira** | Ídem para equipos que trabajan con Jira |

### Integraciones técnicas
| Sink | Nota |
|------|------|
| Webhook (HTTP) | Cualquier sistema interno; el conector más flexible |
| Kafka | Publicar alertas al bus de datos del banco (coherente con su stack de streaming) |
| DataDog | Forward a la plataforma de observabilidad si ya la usan |
| File | Descarga a archivo (auditoría simple) |
| Mail | Correo para reportes/digests |
| Pushover / Yandex Messenger | Notificaciones personales |
| Robusta UI | La plataforma central — todos los incidentes quedan ahí |

---

## Ejemplo de configuración (values.yaml)

```yaml
sinksConfig:
  - robusta_sink:
      name: robusta_ui_sink
      token: "REPLACE_UI_TOKEN"

  - teams_sink:
      name: teams_sre
      # Webhook entrante del canal de Teams del equipo de guardia
      webhook_url: "REPLACE_TEAMS_WEBHOOK_URL"

  # - slack_sink:
  #     name: slack_sre
  #     slack_channel: sre-incidents
  #     slack_token: "xoxb-REPLACE_BOT_TOKEN"

  - pagerduty_sink:
      name: pagerduty_guardia
      # Solo severidad crítica (se configura en routing, ver abajo)
      api_key: "REPLACE_PD_INTEGRATION_KEY"

  - webhook_sink:
      name: webhook_interno
      url: "https://REPLACE_INTERNO/webhooks/robusta"
```

> Cada sink tiene su página de configuración en la doc oficial (ver link arriba). Los placeholders `REPLACE_*` se completan con credenciales del banco — nunca en git.

---

## Routing: quién recibe qué

Robusta enruta por atributos de la alerta — las páginas oficiales de routing soportan:

- **Por severidad**: info → canal de chat; warning → chat; **critical → guardia (PagerDuty/Opsgenie)**
- **Por namespace / team**: cada equipo recibe solo su parte (útil con 9 clusters)
- **Por nombre de alerta**: silenciar ruido conocido, enrutar OOM/pods a un canal específico
- **Por horario**: turnos de guardia (día/noche/fin de semana)
- **Silencing**: silenciar alertas desde el chat con un click, con ventana definida
- **Grouping**: incidentes relacionados llegan agrupados en un thread, no como 40 mensajes

Config de ejemplo de routing por severidad (values.yaml):

```yaml
customPlaybooks:
  - triggers: ["prometheus_alert"]
    filters:
      alert_severity: "critical"
    actions:
      - route_to: [pagerduty_guardia, teams_sre]   # crítico: ambos
  - triggers: ["prometheus_alert"]
    filters:
      alert_severity: "warning"
    actions:
      - route_to: [teams_sre]                       # warning: solo chat
```

---

## Checklist de canales para el piloto

- [ ] Definir el chat del equipo (Teams o Slack) y crear el webhook/bot
- [ ] Definir canal de guardia y su herramienta (PagerDuty/Opsgenie o lo que ya use el banco)
- [ ] Decidir destino de tickets (ServiceNow/Jira) y pedir credenciales de integración
- [ ] Configurar routing por severidad + namespace
- [ ] Probar con incidente simulado: alerta crítica → canal de guardia + chat
- [ ] Verificar que el silencing funciona desde el chat
