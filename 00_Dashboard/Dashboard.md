---
tipo: dashboard
sistema: "⨂ Superestrutura_TBS ⨂"
status: reorganizado-planejamento-ativo
tags:
  - hub
  - painel
  - rainworld
---

# ⨂ PEARL_ARRAY: Complexo Distribuído do Iterador

Painel unificado da **⨂ Superestrutura_TBS ⨂**, organizado em camadas independentes.

---

## 🎯 Foco Atual (Planejamento do Zero)
- [[Modularidade_e_Conexao_Dispositivos]]: **Pilar ativo** — contratos modulares, upgrade de hardware/modelos sem reescrita e entrada fácil de novos dispositivos.

---

## 📐 01_Arquitetura (Visão, Auditoria e Capacidade)
- [[Modularidade_e_Conexao_Dispositivos]]: **Pilar ativo** — contratos modulares, upgrade de hardware/modelos sem reescrita e entrada fácil de novos dispositivos.
- [[Auditoria_Arquitetural_Superestrutura_TBS]]: Pesquisa técnica, gargalos, segurança e validação em campo.
- [[Previsao_Consumo_Recursos]]: Previsão de consumo e sobra de RAM e SSD/HD por nó.
- **Documentação por Nível de Público:**
  - [[Apresentacao_para_Leigos]]: Explicação simples e acessível para apresentar a terceiros.
  - [[Explicacao_Nivel_Medio]]: Visão técnica prática (Linux, redes, APIs e fluxos) sem baixo nível.
  - [[Explicacao_Nivel_Avancado]]: Especificação de engenharia (AVX2, DDR3, KV-cache, WAL, Pydantic e hardening).

---

## 🏗️ 02_Nos_Hardware (Infraestrutura Física)
- [[RTBS_APEX]]: Estação Operacional Primária (i3-1215U / Arch / Hyprland 0.57 Lua / `faster-whisper` + `Piper`).
- [[RTBS_RESTLESS_PULSE]]: Servidor Sentinela 24/7 (Desktop i5-4460 / 8 GB DDR3 dual-channel / AVX2 / HD 256 GB / Debian Headless / `Vosk` + `Qwen3-4B-Instruct-2507` + `SQLite WAL` + Hub Syncthing).
- *Notebook Celeron 2 GB legado:* papel em definição (possível backup frio, *staging* ou watchdog).
- [[PEARL_RELAY]]: Satélite Móvel Remoto (Android / Termux / Syncthing).
- [[Plano_Upgrade_MiniRack]]: Lista de peças e orçamento para futuro Mini PC + Mini-Rack 10".

---

## ⚙️ 03_Servicos (Módulos e Portabilidade)
- [[Padrao_Portabilidade_Servidor]]: Separação `/opt` + `/etc` + `/var/lib`, `install.sh` e migração limpa.
- [[Voz & STT]]: Pipeline híbrido de transcrição offline (`faster-whisper` no APEX + `Vosk` no servidor).
- [[Síntese de Voz]]: Persona auditiva (`JARVIS` via Piper TTS `jarvis-high.onnx` + `pw-play` em streaming).
- [[Guardião de Rede]]: Monitoramento ICMP, RAM/`zram` e retenção automática no SQLite WAL.
- [[Cofre de Backups]]: Sincronização Syncthing sem conflitos (`.stignore` + Trash Can).

---

## 📜 04_Operacao & 05_Logs
- [[Funcionalidades]]: Matriz de recursos e capacidades da superestrutura.
- [[Plano_de_Tarefas_Diarias]]: Roteiro de tarefas diárias e ciclos.
- [[Comandos]]: Catálogo de ferramentas seguras e sintaxe de comandos por voz.
- Logs históricos em `05_Logs/` (`Log Diário - 2026-11-23`, `Log Diário - 2026-11-27`).
