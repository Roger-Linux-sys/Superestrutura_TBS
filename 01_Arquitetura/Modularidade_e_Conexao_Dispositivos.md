---
tipo: arquitetura-ativa
sistema: "⨂ Superestrutura_TBS ⨂"
status: em-planejamento
data: 2026-12-15
tags:
  - modularidade
  - upgrade
  - multi-dispositivo
  - contratos
---

# ⨂ Modularidade, Upgradeabilidade e Conexão Multi-Dispositivo

Área de trabalho ativa do planejamento do zero. Tudo na **⨂ Superestrutura_TBS ⨂** deve obedecer a estes 3 pilares antes de escrevermos código.

---

## 1. Modularidade (Peças Independentes e Trocáveis)
Cada capacidade é um módulo isolado que conversa apenas por **contrato estável (HTTP/JSON + Pydantic ou CLI)** — nunca por acoplamento interno de arquivos ou memória compartilhada:

| Módulo | Responsabilidade Única | Contrato de Entrada/Saída |
|---|---|---|
| **Módulo STT** | Áudio (`16kHz mono`) → Texto | `POST /transcribe` → `{"text", "lang", "ms"}` |
| **Módulo TTS** | Texto (EN) → Áudio em streaming | `POST /speak` (chunks frase a frase → `pw-play`) |
| **Módulo Roteador / LLM** | Texto → Intent estruturado (Pydantic) ou resposta | `POST /intent` → `{"action", "target", "confirm", "reply"}` |
| **Módulo RAG / Memória** | Consulta semântica (`sqlite-vec`) + resurfacing no vault | `POST /memory/query` → top-k trechos + notas |
| **Módulo Executor** | Executa apenas intents da whitelist no SO local | `jarvis-remote-trigger.sh` / `hyprctl` |
| **Módulo Guardião** | Ping ICMP + métricas RAM/`zram` + `/healthz` | SQLite `WAL` + limpeza automática |
| **Módulo `PEARL_HUD`** *(opcional)* | Visualização Canvas 2D (`pretty-events`, MIT) só no `RTBS_APEX` | Consome `GET /events/stream` do `PULSE` |

**Regra de ouro:** Se o módulo de LLM ou o `PEARL_HUD` caírem ou forem desligados, STT, TTS, Executor por whitelist direta e Syncthing **continuam funcionando normalmente**. O `RTBS_RESTLESS_PULSE` permanece 100% headless; toda arte visual roda exclusivamente no `RTBS_APEX`.

---

## 2. Upgradeabilidade (Trocar Hardware ou IA Sem Reescrever)
Ver também [[Padrao_Portabilidade_Servidor]] e [[Plano_Upgrade_MiniRack]].

- **Troca de servidor (Notebook Celeron legado → Desktop i5-4460 8 GB / futuro Mini PC):**
  - Código em `/opt/superestrutura/`, configuração em `/etc/superestrutura/env`, dados vivos em `/var/lib/superestrutura/`.
  - `install.sh` detecta `avx2` automaticamente para compilar `llama.cpp` com ou sem aceleração vetorial.
- **Troca de modelo sem mexer nos clientes:**
  - `Vosk` ↔ `faster-whisper` ↔ outro engine de STT atrás do mesmo `POST /transcribe`.
  - `Qwen 0.5B` ↔ `Qwen 3B/7B` (quando houver RAM) apenas mudando o caminho do `.gguf` no `.env`.
- **Baixa latência desde o início:**
  - Streaming frase a frase no TTS (inspirado no `DeNmHVyon0z`) e zero raciocínio longo (*thinking*) em comandos simples.

---

## 3. Fácil Conexão com Outros Dispositivos (Multi-Device)
Qualquer novo dispositivo (celular `PEARL_RELAY`, tablet, outro notebook, futuro microfone ESP32/Raspberry) deve conseguir entrar na Superestrutura em **3 passos simples**:

1. **Descoberta de Rede Dupla (Tailscale + Fallback LAN):**
   - Cliente tenta `https/http` via **Tailscale** (`rtbs-restless-pulse`, timeout curto `1.5s`).
   - Se a internet cair ("puxar o cabo"), cai automático para o **IP fixo da LAN** ou `rtbs-restless-pulse.local` (`avahi-daemon`).
2. **Autenticação Padronizada por Dispositivo:**
   - Cada dispositivo recebe um token/chave própria (`X-JARVIS-Key` + identificador `X-Device-ID`), permitindo revogar um aparelho perdido sem derrubar os outros.
3. **Capacidades Declaradas (*Capabilities*):**
   - Ao se conectar, um dispositivo só precisa implementar o que ele tem:
     - *Dispositivo só de entrada* (ex.: celular/mic): envia áudio para `/transcribe` ou texto para `/intent`.
     - *Dispositivo executor* (ex.: `RTBS_APEX`): expõe apenas gatilhos seguros via SSH restrito (`command=`) ou endpoint local autenticado.
     - *Dispositivo de sincronização* (ex.: qualquer nó com Obsidian): entra na malha do **Syncthing** com o mesmo `.stignore`.

---

## 4. Contratos Fechados (Especificação v1)

### 4.1 Contratos HTTP / JSON (Pydantic)
Toda comunicação entre nós exige os headers `X-JARVIS-Key` e `X-Device-ID`.

**`POST /transcribe`** *(entrada: `multipart/form-data` com áudio `16kHz mono PCM/WAV`)*
```json
// Saída 200 OK
{
  "text": "abre o terminal",
  "lang": "pt",
  "engine": "faster-whisper | vosk",
  "ms": 410
}
```

**`POST /intent`** *(roteamento de comando + catálogo YAML)*
```json
// Entrada
{
  "text": "abre o terminal",
  "device_id": "pearl_relay"
}q

// Saída 200 OK (validada por Pydantic antes de executar)
{
  "intent": "exec_terminal",
  "action": "exec",
  "target": "kitty",
  "permission": "free | voice_confirm | blocked",
  "executed": true,
  "reply_en": "Opening terminal."
}
```

**`POST /speak`** *(síntese local no `RTBS_APEX` em streaming frase a frase)*
```json
// Entrada
{
  "text_en": "Systems online. Two tasks pending today.",
  "priority": "normal | alert"
}

// Saída 200 OK
{ "status": "spoken", "ms": 180 }
```

**`POST /memory/query`** *(RAG `sqlite-vec` + resurfacing de notas no `PEARL_ARRAY`)*
```json
// Entrada
{ "query": "hyprland floating window", "top_k": 3 }

// Saída 200 OK
{
  "chunks": [
    { "source": "hyprland.lua", "text": "...", "score": 0.89 }
  ]
}
```

**`GET /healthz`** *(read-only, sem bloquear escrita do SQLite WAL)*
```json
{
  "status": "alive",
  "db_wal": "ok",
  "ram_free_mb": 1240,
  "zram_used_mb": 42,
  "modules": { "vosk": "up", "llm": "idle", "syncthing": "up" }
}
```

**`GET /events/stream`** *(SSE/JSON para o `PEARL_HUD` no `RTBS_APEX` — só gera tráfego quando o HUD está aberto)*
```json
{
  "t": 1797377569,
  "group": "STT | TTS | LLM | GUARDIAO | SYNCTHING | HYPRCTL",
  "type": "transcribe_ok | intent_exec | ping_ok | retry",
  "ok": true,
  "latency_ms": 410
}
```

---

### 4.2 Cadastro de Dispositivos (`/etc/superestrutura/devices.yaml`)
Para conectar um novo aparelho (celular, tablet, outro notebook ou mic), basta adicionar uma entrada e gerar uma chave:

```yaml
devices:
  rtbs_apex:
    role: workstation
    capabilities: [stt, tts, executor]
    max_permission: voice_confirm   # pode confirmar ações sensíveis por voz
    key_sha256: "<hash-da-chave-apex>"

  pearl_relay:
    role: mobile
    capabilities: [mic_remote, sync]
    max_permission: free            # satélite remoto nunca executa ação destrutiva
    key_sha256: "<hash-da-chave-celular>"
```

---

### 4.3 Configuração Única de Ambiente (`/etc/superestrutura/env`)
Mudar de máquina (ex.: Desktop i5-4460 8 GB + HD 256 GB → futuro upgrade, ou fallback no Celeron) exige alterar apenas este arquivo e rodar `install.sh`:

```dotenv
# Rede (Tailscale primário + fallback automático para LAN)
TAILSCALE_HOST=rtbs-restless-pulse
LAN_FALLBACK_IP=192.168.1.50
API_PORT=8080

# Caminhos portáveis
CODE_DIR=/opt/superestrutura
DATA_DIR=/var/lib/superestrutura

# Modelos (i5-4460 8GB dual-channel: Qwen3-4B-Instruct-2507 residente sem <think>)
STT_ENGINE=vosk
VOSK_MODEL_PATH=/var/lib/superestrutura/models/vosk-model-small-pt-0.3
LLM_MODEL_PATH=/var/lib/superestrutura/models/qwen3-4b-instruct-2507-q4_0.gguf
LLM_CTX_SIZE=8192
LLM_KV_TYPE=q8_0
LLM_REASONING=off
LLM_IDLE_TIMEOUT_SEC=0

# Telemetria e retenção
SQLITE_PATH=/var/lib/superestrutura/telemetry.db
LOG_RETENTION_DAYS=14
```

---

## Status dos Contratos
- [x] Definir o contrato JSON exato de `/transcribe`, `/intent`, `/speak`, `/memory/query` e `/healthz`.
- [x] Definir o formato único do `/etc/superestrutura/env` compartilhado entre módulos.
- [x] Definir como um novo dispositivo é cadastrado (`devices.yaml` + hash de chave por aparelho).
