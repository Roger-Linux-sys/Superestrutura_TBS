---
tipo: explicacao-avancada
sistema: "⨂ Superestrutura_TBS ⨂"
publico: avancado
data: 2026-12-16
tags:
  - arquitetura
  - engenharia
  - benchmarks
  - seguranca
---

# ⨂ Superestrutura_TBS ⨂ — Especificação de Engenharia (Nível Avançado)

Referência técnica completa para engenheiros/avaliadores: decisões de baixo nível, restrições físicas de banda de memória, contratos de fronteira, concorrência e mitigação de falhas.

---

## 1. Topologia de Hardware e Restrições Físicas

### `RTBS_RESTLESS_PULSE` (Desktop i5-4460 Haswell, 4C/4T, AVX2/FMA, 8 GB DDR3-1600 Dual-Channel, HD 256 GB SATA, Debian 13 Headless)
- **Gargalo dominante de inferência:** largura de banda de RAM em CPU-only. DDR3-1600 dual-channel entrega **~15–20 GB/s reais** (~25,6 GB/s teóricos). Pela aproximação $\text{tok/s} \approx \frac{\text{Banda}_{\text{GB/s}}}{\text{Pesos}_{\text{GB}}}$:
  - `Qwen3-4B-Instruct-2507` em `Q4_0` (`2.38 GB`, com *online repacking* AVX2 no `llama.cpp`) ou `Q4_K_M` (`2.50 GB`) atinge **~6–8,5 tok/s** em decode e **~3,67 GiB** totais de RAM com `-c 8192 -ctk q8_0 -ctv q8_0`.
  - Mantém **~3,5–4,0 GB livres** para Debian (~400 MB), `Vosk` (~300 MB), `sqlite-vec` + `fastembed` (`bge-small-en-v1.5`, ~120 MB), `FastAPI` e `Syncthing`.
- **Por que `Qwen3-4B-Instruct-2507` (Non-Thinking) venceu `Qwen2.5-Coder-3B` e `1.5B`:**
  - `Qwen3` com `<think>` ativo é inviável em CPU (63,7s/prompt no *Local Agent Bench Round 3*). A variante `Instruct-2507` remove o overhead de raciocínio oculto e entrega `BFCL-v3` **61.9**, `TAU1-Retail` **48.7**, `MultiPL-E` **76.8** e `86.7%` em `assist-mini` (*Home LLM Leaderboard*), contra `0.670` Agent Score / `0.500` Restraint do `qwen2.5:3b` e `35.9%` `assist` do `qwen3-1.7b`.
- **Otimização de prefill:** `--parallel 1` + `--slot-save-path` no `llama-server` mantém o system prompt + catálogo YAML pré-calculados em disco/KV (restore em ~350 ms em vez de reprocessar o contexto a cada comando) + `-t 4` (apenas núcleos físicos).

### `RTBS_APEX` (Lenovo IdeaPad 1, i3-1215U 2P+4E AVX2, 12 GB DDR4, Arch Linux, Hyprland 0.57 Lua nativa, PipeWire)
- **STT residente:** `faster-whisper` (`small`, `compute_type="int8"`, `beam_size=1`, `cpu_threads=4`, `vad_filter=True` via Silero VAD nativo em CTranslate2). Elimina cold-start de 10s+ mantendo ~1,5 GB em RAM com latência **< 1,5s**.
- **TTS em streaming:** `piper-tts` (`glados-high.onnx`, `en_US`, `22050Hz`) pré-aquecido via `PiperVoice.load()` + chunking por pontuação direto para `pw-play` (`s16le`, mono) via stdin pipe (**~150–200 ms** até o primeiro fonema).
- **Observabilidade (`PEARL_HUD`):** fork otimizado do `MoulikRT/pretty-events` (MIT, Canvas 2D puro). Remove `drawFinish()` (`globalCompositeOperation='overlay'` por pixel), limita pool de partículas, move painéis estáticos para CSS Grid `1px` (update a 4 Hz) e consome `GET /events/stream` (SSE) — custo de **0 MB** no servidor quando fechado.

---

## 2. Concorrência, Armazenamento e Resiliência
- **SQLite `WAL`:** `PRAGMA journal_mode=WAL; synchronous=NORMAL; busy_timeout=5000;` com padrão *single-writer* via `queue.Queue` dedicada (para o daemon ICMP/telemetria) e conexões *read-only* (`PRAGMA quick_check` no `/healthz` e leituras do briefing) — elimina `SQLITE_BUSY`. Retenção automática de 14 dias + `wal_checkpoint(TRUNCATE)` periódico.
- **Proteção de disco sem UPS/bateria (desktop + HD 256 GB):** `smartctl -H` no disco raiz detectado com `lsblk` na validação inicial, `/etc/fstab` com `data=ordered,barrier=1,errors=remount-ro`, `hdparm -W 0` *(não aplicado nesta versão)*, `zram` (`zstd`) + `MemoryMax` / `OOMScoreAdjust=-500` nos units `systemd`.
- **Dual-path de rede (Tailscale + LAN Fallback):** NAT traversal via UDP 41641 com fallback automático DERP TCP 443 fora de casa; se a WAN cair, clientes tentam Tailscale (`1.5s` connect-timeout) e caem para IP fixo LAN / `.local` (`avahi-daemon`).
- **Portabilidade (`/opt` vs `/etc` vs `/var/lib`):** código versionado em `/opt/superestrutura/`, segredos/env em `/etc/superestrutura/env` + `devices.yaml`, estado vivo e modelos em `/var/lib/superestrutura/`. Script `install.sh` detecta `avx2` em `/proc/cpuinfo` para compilar `llama.cpp` com ou sem flags vetoriais.

---

## 3. Segurança e Fronteiras de Confiança
1. **Roteamento + Pydantic:** Whitelist determinística antes do LLM (~30%–85% dos comandos curtos em `< 5 ms`, inspirado no `prefer_local_intents`); saídas do LLM passam por **schema Pydantic estrito** (`Literal`, tipos validados) + **catálogo YAML em 3 níveis** (`free` / `voice_confirm` / `blocked`) antes de invocar `subprocess.run([...], shell=False)`.
2. **Prevenção de Voice/Prompt Injection:** transcrições de voz e dados externos (IMAP/conectores) são tratados como entrada não confiável; leitura (`free`) é isolada de escrita/execução (`voice_confirm` ou `blocked`).
3. **Hardening de Rede e SSH:** FastAPI bind exclusivo na interface Tailscale/LAN controlada, header `X-JARVIS-Key` validado com `secrets.compare_digest` + `X-Device-ID` (`devices.yaml`), `SlowAPI` rate limiting, `/docs` e `/redoc` desabilitados. Execução remota `PULSE → APEX` via chave `ed25519` em `authorized_keys` com `restrict,command="/usr/local/bin/jarvis-remote-trigger.sh"` (sem shell/PTY/forwarding, e nenhum daemon rodando como `root`).
