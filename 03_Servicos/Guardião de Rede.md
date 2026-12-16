---
tipo: servico
modulo: Rede
hospedeiro: RTBS_RESTLESS_PULSE (i5-4460)
alvo_ping: 1.1.1.1
intervalo: 15s
tags:
  - servico
  - rede
---

# Serviço: Guardião de Rede

Daemon em background no [[RTBS_RESTLESS_PULSE]] que audita a qualidade e estabilidade da conexão de internet.

## Comportamento
- Monitora latência e perda de pacotes.
- Registra quedas em banco de dados local.
- Notifica o [[RTBS_APEX]] caso o link externo caia.
- Alimenta os dados de rede do [[Log Diário]].
