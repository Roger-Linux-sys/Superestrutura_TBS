---
tipo: auditoria
sistema: "⨂ Superestrutura_TBS ⨂"
data: 2026-11-27
status: aprovado-para-implementacao
tags:
  - arquitetura
  - stt
  - tts
  - llm
  - seguranca
---

# ⨂ Auditoria Arquitetural & Blueprint — Superestrutura_TBS

Resumo operacional consolidado para o cofre [[Dashboard|PEARL_ARRAY]]. O relatório completo com código de referência e inventário de pacotes está em `relatorio_tecnico_superestrutura_tbs.md`.

---

## 1. Decisões Críticas por Nó

### [[RTBS_APEX]] (i3-1215U, 12GB DDR4, AVX2, Arch + Hyprland 0.57 Lua)
- **STT (`faster-whisper`):** Daemon residente via FastAPI (`compute_type="int8"`, `beam_size=1`, `cpu_threads=4`, `vad_filter=True` com Silero VAD nativo). Consome **~1.5 GB RAM** e derruba a latência de 10s+ para **< 1.5s** em falas curtas. Ver [[Voz & STT]].
- **TTS (`piper-tts` + `pw-play`):** Daemon com `PiperVoice.load()` pré-aquecido no boot e streaming raw PCM (`s16le`, `22050Hz`) direto para `pw-play`. Primeira sílaba em **~150–200ms**. Respostas sempre em inglês (`glados-high.onnx`). Ver [[Síntese de Voz]].
- **Execução Remota Segura:** Chave SSH `ed25519` do servidor restrita em `authorized_keys` com `restrict,command="/usr/local/bin/jarvis-remote-trigger.sh"` (sem shell interativo, apenas comandos `hyprctl` pré-aprovados).

### [[RTBS_RESTLESS_PULSE]] (Desktop i5-4460 AVX2, 8GB DDR3 dual-channel, HD 256GB, Debian headless)
- **Vosk (`vosk-model-small-pt-0.3`):** **~350–400 MB RAM** totais (com FastAPI e `OMP_NUM_THREADS=1`). Sempre rodar via `run_in_threadpool` para não travar o event loop do FastAPI.
- **LLM (`Qwen3-4B-Instruct-2507` `Q4_0`/`Q4_K_M` via `llama.cpp`):**
  - **Configuração final aprovada:** Sem modo `<think>` (`LLM_REASONING=off`), `-c 8192`, KV `q8_0`, `--slot-save-path` para cache do system prompt e **whitelist local antes do LLM**. Compilação nativa com AVX2 no `i5-4460` (~6–8,5 tok/s, **~3,67 GiB** com KV, deixando **~3,5–4,0 GB livres**).
  - *Nota:* Se rodar em fallback no notebook Celeron legado (sem AVX2, 2 GB), usar `Qwen 0.5B` compilado com `-DGGML_NATIVE=OFF -DGGML_AVX2=OFF` e `MemoryMax=950M`.
- **RAG Enxuto:** `sqlite-vec` (~15 MB) + `fastembed` (`BAAI/bge-small-en-v1.5`, ~90 MB) indexando a spec Lua do Hyprland 0.57 e o catálogo YAML de ferramentas (3 níveis: `free`, `voice_confirm`, `blocked`).
- **Proteção contra Queda de Energia (desktop sem nobreak + HD 256 GB):**
  - Validar saúde física com `smartctl -H` no disco raiz detectado com `lsblk` antes de subir 24/7.
  - `/etc/fstab` com `data=ordered,barrier=1,errors=remount-ro` + `hdparm -W 0` *(não aplicado nesta versão)*.
  - SQLite em `journal_mode=WAL`, `synchronous=NORMAL`, `busy_timeout=5000`, writer único via `queue.Queue` e checkpoint periódico a cada 15 min. Ver [[Guardião de Rede]].

### [[PEARL_RELAY]] (Android + Termux + Syncthing)
- **Acesso Remoto (Escola / Externo):** **Tailscale** em todos os nós (sem port forwarding; NAT traversal via UDP 41641 com fallback automático para DERP TCP 443). MagicDNS ativado.
- **Sync Sem Conflitos:** Hub no `RTBS_RESTLESS_PULSE` (24/7) + `.stignore` ignorando `.obsidian/workspace*` e `.obsidian/cache` + Trash Can Versioning (30 dias). Ver [[Cofre de Backups]].

---

## 2. Segurança Obrigatória
1. **FastAPI:** Bind exclusivo no IP do Tailscale (`100.x.y.z`), header `X-JARVIS-Key` com `secrets.compare_digest`, rate limit via `SlowAPI` (`30/minute`), `/docs` e `/redoc` desabilitados.
2. **Prevenção de Voice Injection:** Nunca usar `shell=True` ou `os.system()`. Whitelist estrita de intents, sanitização regex e confirmação por voz obrigatória para ações destrutivas.

---

## 3. Ordem de Implementação (10 Fases)
1. Base do `RTBS_RESTLESS_PULSE` (Debian no Desktop i5-4460, `smartctl -H` no disco raiz detectado com `lsblk`, Tailscale + IP fixo LAN/mDNS, `ext4` seguro, `hdparm -W 0` *(não aplicado nesta versão)*, `zram`).
2. Vosk no servidor (`/relay/transcribe` com `run_in_threadpool`, `OOMScoreAdjust=-500`).
3. SQLite WAL + `/healthz` + `GET /events/stream` + daemon ICMP + timer de checkpoint e purge automático de logs (>14 dias).
4. Compilação nativa do `llama.cpp` (com AVX2) + `Qwen3-4B-Instruct-2507` (`Q4_0`, `--slot-save-path`, sem `<think>`).
5. RAG (`sqlite-vec` + `fastembed`) com spec Lua Hyprland 0.57 + catálogo YAML.
6. Daemon STT `faster-whisper` no `RTBS_APEX`.
7. Daemon TTS `Piper` + `pw-play` no `RTBS_APEX`.
8. Hardening (API key, SlowAPI, SSH restrito `command=` sem `root`, validação estrita com **Pydantic** + sanitização de voz).
9. Integração ponta a ponta + fallback LAN automático (teste "puxar o cabo") + Syncthing com `.stignore` e `MemoryMax=350M`.
10. Briefing matinal automatizado (`07:30`) + instrumentação de latência (fim da fala → 1ª sílaba Piper) + soak test de 24h.

---

## 4. Requisitos de Confiabilidade em Campo (Validação Prática)
- **Stress de RAM (`zram` + `systemd`):** `zram` (`zstd`, 512 MB–1 GB) absorve picos sem desgastar o SSD; `MemoryMax` no Syncthing (`350M`) e LLM (`950M`) + `OOMScoreAdjust=-500` na API principal impedem que uploads de fotos derrubem o serviço de voz.
- **SQLite WAL + Retenção:** `WAL` + `busy_timeout=5000` evita `database is locked` entre leituras do briefing e escritas do [[Guardião de Rede]]; limpeza automática de registros antigos preserva o Kingston A400.
- **Modo Offline Real (Fallback LAN):** se a internet cair e o Tailscale perder coordenação, scripts do [[RTBS_APEX]] e [[PEARL_RELAY]] tentam o IP Tailscale (`1.5s` timeout) e caem automaticamente para IP fixo da LAN / `.local` (`avahi-daemon`).
- **Contrato Pydantic + Menor Privilégio:** toda resposta da IA passa por schema Pydantic (`Literal` / whitelist) antes de chamar `hyprctl`; nenhum daemon ou script de voz roda como `root`.
- **Benchmarks Reais:** cronometrar latência fim da fala → início do `pw-play` (caminho APEX vs. fallback Celeron) + monitoramento contínuo de RAM/zram por 24h.

---

## 5. Limites Arquiteturais (O que NÃO usar)
- **Computer Use visual (screenshots em loop):** **Rejeitado** como camada de controle. Custo de 5x–20x em tokens, latência alta por passo e inviável para inferência local no `RTBS_RESTLESS_PULSE` (i5-4460 / 8 GB) e `RTBS_APEX` (12 GB).
- **Alternativa mantida:** controle determinístico via `hyprctl` + SSH restrito + catálogo YAML com whitelist e validação **Pydantic**.
- **Exceção futura pontual (portais web sem API):** usar automação leve baseada em DOM (`browser-use` / Playwright) ou ações Wayland isoladas (`grim` + `ydotool`/`wtype`) exclusivamente atrás do catálogo de ferramentas — nunca controle visual livre da tela.
