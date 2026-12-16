# ⨂ Superestrutura_TBS ⨂

Infraestrutura distribuída e **100% offline/local** de assistência inteligente por voz, telemetria e automação em Linux, construída com foco em **soberania digital**, **modularidade** e **hardware reaproveitado**.

## Arquitetura dos Nós
- **`RTBS_APEX`:** Estação principal (Arch Linux + Hyprland 0.57 Lua, PipeWire) — STT residente (`faster-whisper`), TTS (`piper-tts` + `pw-play`) e painel visual `PEARL_HUD`.
- **`RTBS_RESTLESS_PULSE`:** Servidor 24/7 headless (Desktop i5-4460, 8 GB DDR3, Debian 12) — API `FastAPI`, `Vosk`, `Qwen3-4B-Instruct-2507` + RAG (`sqlite-vec`), `SQLite WAL` e hub `Syncthing`.
- **`PEARL_RELAY`:** Satélite móvel (Android + Termux + Syncthing) via `Tailscale` com fallback automático na LAN.
- **`PEARL_ARRAY`:** Cofre de documentação e observabilidade em Markdown (Obsidian).

## Estrutura do Repositório
- `00_Dashboard/` — Painel central (`Dashboard.md`)
- `01_Arquitetura/` — Auditoria, contratos modulares, consumo de recursos e explicações (leigos, médio e avançado)
- `02_Nos_Hardware/` — Especificações dos nós e planos de upgrade
- `03_Servicos/` — Portabilidade, STT, TTS, Guardião de Rede e Syncthing
- `04_Operacao/` — Cronograma, funcionalidades e catálogo de comandos
- `05_Logs/` — Registros técnicos de marcos do projeto
