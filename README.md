



# ⨂ Superestrutura_TBS ⨂

Infraestrutura distribuída com **processamento 100% local** de assistência inteligente por voz, telemetria e automação em Linux, construída com foco em **soberania digital**, **modularidade** e **hardware reaproveitado**. *(Nota: o acesso remoto via Tailscale depende do serviço de coordenação deles.)*

## Vídeo de Apresentação
https://github.com/user-attachments/assets/4e80eae7-674e-4631-9940-4908b5dd2c12
- **[assets/superestrutura_tbs_launch.mp4](assets/superestrutura_tbs_launch.mp4)** (`1920x1080`, `30 fps`, `33s`, `2.7 MB`) — *Renderizado localmente com Remotion + FFmpeg (`-14.0 LUFS`), voz sintética local via Piper TTS (`glados-high.onnx`, `en_US`).*
- *Aviso:* áudio gerado localmente por modelo comunitário de voz sintética inspirado em GLaDOS (Portal/Valve), apenas para demonstração educacional e sem fins lucrativos. Os pesos do modelo não estão incluídos neste repositório. Sem afiliação com a Valve Corporation.

## Estado Atual das Capacidades
- **Funciona hoje:**
  - TTS local via Piper TTS (`glados-high.onnx`, `en_US`, `22050 Hz`).
  - Gravação de áudio por `Super + J` / `Super + Shift + J` no Hyprland com resposta fixa.
  - Vault Obsidian (`PEARL_ARRAY`) e documentação estruturada.
  - Vídeo de apresentação (`assets/superestrutura_tbs_launch.mp4`).
- **Pronto no kit, não testado:**
  - Kit de deploy v0 (`~/superestrutura-deploy`, fora deste repositório) com API `FastAPI` mínima (`/healthz` público; `/intent` stub com `device_id`), `env.example`, `install.sh`, units `systemd` e scripts auxiliares (`wal-prune.sh`, `wifi-nosleep.sh`). Ainda não testado no hardware.
- **Planejado:**
  - Instalação do Debian 13 no desktop `i5-4460` (`RTBS_RESTLESS_PULSE`).
  - STT (`faster-whisper` no `RTBS_APEX` e `Vosk` no servidor), LLM `Qwen3-4B-Instruct-2507 Q4_0` + RAG (`sqlite-vec`), catálogo de permissões e roteamento real em `/intent`.
  - Guardião de Rede, briefing matinal, `Syncthing`, `PEARL_RELAY` (Android/Termux), `PEARL_HUD` e Ethernet cabeada no futuro.

## Arquitetura dos Nós
- **`RTBS_APEX`:** Estação principal (Arch Linux + Hyprland 0.57 Lua, PipeWire) — hoje roda TTS local e gravação com resposta fixa; planejado: STT residente (`faster-whisper`) e painel visual `PEARL_HUD`.
- **`RTBS_RESTLESS_PULSE`:** Servidor 24/7 headless **ainda não instalado** (Desktop i5-4460, 8 GB DDR3, HD 256 GB, Debian 13, Wi-Fi nativo / Ethernet no futuro) — planejado: API `FastAPI`, `Vosk`, `Qwen3-4B-Instruct-2507 Q4_0` + RAG (`sqlite-vec`), `SQLite WAL` e hub `Syncthing`.
- **`PEARL_RELAY`:** Satélite móvel planejado (Android + Termux + Syncthing) via `Tailscale` (dependente da coordenação da Tailscale) com fallback na LAN.
- **`PEARL_ARRAY`:** Cofre de documentação e observabilidade em Markdown (Obsidian).

## Estrutura do Repositório
- `00_Dashboard/` — Painel central (`Dashboard.md`)
- `01_Arquitetura/` — Auditoria, contratos modulares, consumo de recursos e explicações (leigos, médio e avançado)
- `02_Nos_Hardware/` — Especificações dos nós e planos de upgrade
- `03_Servicos/` — Portabilidade, STT, TTS, Guardião de Rede e Syncthing
- `04_Operacao/` — Cronograma, funcionalidades e catálogo de comandos
- `05_Logs/` — Registros técnicos de marcos do projeto
