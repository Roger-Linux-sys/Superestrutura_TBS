---
tipo: catalogo
modulo: Automacoes
executor: RTBS_APEX & RTBS_RESTLESS_PULSE
tags:
  - comandos
  - tools
---

# Catálogo de Comandos Seguros

Lista de ações autorizadas mapeadas para o processador de intenções de [[Voz & STT]].

## 🟢 Comandos Livres (Leitura e Interface)
- `checar memoria`: Consulta RAM livre no [[RTBS_RESTLESS_PULSE]] ou [[RTBS_APEX]].
- `checar rede`: Consulta status do [[Guardião de Rede]].
- `travar sessao`: Dispara `hyprlock` no [[RTBS_APEX]].
- `abrir workspace <n>`: Alterna espaço de trabalho no Hyprland.

## 🟡 Comandos com Confirmação Prévia
- `reiniciar servidor`: Exige palavra de confirmação antes de disparar reboot no [[RTBS_RESTLESS_PULSE]].
- `sincronizar agora`: Força disparo imediato do [[Cofre de Backups]].
