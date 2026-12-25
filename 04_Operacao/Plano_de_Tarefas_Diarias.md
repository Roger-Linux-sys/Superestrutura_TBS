---
tipo: cronograma
sistema: "⨂ Superestrutura_TBS ⨂"
status: planejado
tags:
  - roadmap
  - tasks
---

# ⨂ Superestrutura_TBS ⨂ — Roteiro & Cronograma de Tarefas (Dia a Dia)

Este planejamento divide a construção da **⨂ Superestrutura_TBS ⨂** em tarefas diárias modulares.

---

## [[Dia 1: A Voz do JARVIS no IdeaPad]]
- [x] Instalar o motor de síntese neural **Piper TTS** e baixar modelo de voz.
- [x] Gerar efeitos sonoros de feedback de escuta (`blip_on` / `blip_off`).
- [x] Criar script de gravação `~/bin/jarvis-record` via PipeWire.
- [x] Adicionar os atalhos `Super + J` e `Super + Shift + J` no `hyprland.lua`.
- [x] **Validação**: Teste com voz sintética comunitária e canal de áudio limpo aprovado com sucesso!

## [[Dia 2: Servidor Headless no RTBS_RESTLESS_PULSE (i5-4460)]] (Próximo Passo)
- [x] Gravar ISO do Debian 13 (13.8) Server Netinst em pendrive.
- [ ] Validar saúde física do HD de 256 GB (`smartctl -H` no disco raiz detectado com `lsblk`).
- [ ] Instalar Debian 13 Server mínimo (sem interface gráfica) no desktop i5-4460.
- [ ] Habilitar na BIOS: `Restore on AC Power Loss` (se disponível na placa-mãe).
- [ ] Configurar chaves SSH sem senha (`restrict,command=`) entre [[RTBS_APEX]] e [[RTBS_RESTLESS_PULSE]].
- **Validação**: Acessar o [[RTBS_RESTLESS_PULSE]] via SSH em Wi-Fi (Ethernet no futuro) e base headless enxuta.

## [[Dia 3: Cérebro Backend & STT Offline]]
- [ ] Configurar **Vosk** (`vosk-model-small-pt-0.3`) no [[RTBS_RESTLESS_PULSE]] para transcrição ultraleve de comandos remotos vindos do [[PEARL_RELAY]].
- [ ] Subir daemon **faster-whisper** (`int8`, `beam_size=1`) residente em memória no [[RTBS_APEX]] com corte de silêncio (`sox`) para transcrição local em <1.5s.
- [ ] Criar a API local em FastAPI (:8080) no [[RTBS_RESTLESS_PULSE]] com endpoints `/transcribe`, `/intent` (whitelist + `Qwen3-4B-Instruct-2507` + Pydantic), `/memory/query` e `/healthz`.
- [ ] Registrar serviço no systemd do servidor (`jarvis-daemon.service`).
- [ ] Conectar os scripts do [[RTBS_APEX]] com a API do [[RTBS_RESTLESS_PULSE]].
- **Validação**: Falar no [[RTBS_APEX]] (`faster-whisper`) e no [[PEARL_RELAY]] (`Vosk`) com comandos curtos abaixo de 1.5s, com processamento 100% local (acesso remoto via Tailscale depende do serviço de coordenação deles).

## [[Dia 4: Briefing Matinal & Guardião de Rede]]
- [ ] Criar daemon de monitoramento contínuo de ping salvando em SQLite.
- [ ] Implementar saudação dinâmica ("Bom dia", "Boa tarde", "Boa noite") com métricas.
- [ ] Adicionar hook `exec-once` no Hyprland para rodar o briefing no boot.
- [ ] Encadeamento de escuta pós-briefing para perguntas imediatas.
- **Validação**: Logar no desktop e ouvir o JARVIS dar bom dia com telemetria real.

## [[Dia 5: Celular & Integração no Obsidian]]
- [ ] Instalar **Syncthing** no [[RTBS_APEX]], [[RTBS_RESTLESS_PULSE]] e [[PEARL_RELAY]].
- [ ] Sincronizar a pasta `~/PEARL_ARRAY` entre os três nós.
- [ ] Criar gerador de notas diárias automáticas em `Logs_Diarios/`.
- [ ] Configurar atalho no celular via Termux para comandos remotos.
- **Validação**: Ver a nota do dia criada pelo [[RTBS_RESTLESS_PULSE]] aparecer na Graph View do Obsidian.
