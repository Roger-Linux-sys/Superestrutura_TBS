---
tipo: planejamento-capacidade
sistema: "⨂ Superestrutura_TBS ⨂"
data: 2026-12-16
tags:
  - recursos
  - ram
  - armazenamento
  - benchmarks
---

# ⨂ Previsão de Consumo e Sobra de Recursos

Estimativa detalhada do quanto cada serviço da **⨂ Superestrutura_TBS ⨂** consome de **RAM** e **Armazenamento**, e quanto sobra livre em cada máquina.

---

## 1. Servidor 24/7 — [[RTBS_RESTLESS_PULSE]] (Desktop i5-4460)
**Capacidade total:** `8.192 MB` (8 GB RAM DDR3) | **Disco:** `256 GB` (HD SATA já incluso — R$ 0)

### 1.1 Memória RAM (Operação Contínua 24/7 com Tudo Residente)

| Componente | Consumo Estimado | Observação |
|---|---:|---|
| Debian Server headless (SO base) | ~350–450 MB | Sem interface gráfica |
| Python + FastAPI + SlowAPI + SQLite WAL | ~80–120 MB | API + `GET /events/stream` (`PEARL_HUD`) |
| Vosk (`vosk-model-small-pt-0.3`) | ~250–300 MB | Residente para comandos do celular |
| Tailscale + Syncthing + Avahi | ~120–200 MB | Syncthing com `MemoryMax` protetivo |
| `Qwen3-4B-Instruct-2507` (`Q4_0`/`Q4_K_M`, `-c 8192`, KV `q8_0`, sem `<think>`) | ~3.670 MB *(com KV cache)* | **Residente 24/7 na RAM** (~6–8,5 tok/s em DDR3 dual-channel) |
| RAG (`sqlite-vec` + `fastembed` `bge-small-en-v1.5`) | ~105–150 MB | Embeddings + busca vetorial |
| **Total consumido (tudo ativo junto)** | **~4,2 a 4,5 GB** | |
| **RAM física livre que sobra** | **~3,5 a 4,0 GB livres** | Suficiente para cache de disco, picos e serviços extras |

*(Mesmo sem interface gráfica, manter `zram` leve de 1 GB + `MemoryMax` nos serviços continua como boa prática de estabilidade).*

---

### 1.2 Armazenamento (HD 256 GB SATA)

| Item | Espaço Consumido |
|---|---:|
| Debian Server headless + dependências (`cmake`, `gcc`, `python3`, `tailscale`, `syncthing`) | ~4,0 – 6,0 GB |
| `llama.cpp` compilado (com AVX2) + `Qwen3-4B-Instruct-2507` (`.gguf`) | ~2,4 – 2,6 GB |
| Modelo Vosk (`vosk-model-small-pt-0.3`) + venv Python + `fastembed` | ~0,6 – 0,8 GB |
| Banco SQLite WAL (telemetria + índice vetorial `sqlite-vec`) com limpeza de 14 dias | ~0,05 – 0,2 GB |
| Vault Obsidian (`PEARL_ARRAY` + `.stversions` de 30 dias) | ~0,1 – 0,5 GB |
| **Total do sistema + IA** | **~6 a 10 GB** |
| **Espaço livre que sobra no HD de 256 GB** | **~245 GB livres** *(para backup de fotos do celular e arquivos)* |

---

## 2. Estação Principal — [[RTBS_APEX]]
**Capacidade total medida:** `11.677 MiB` (~11,4 GiB RAM DDR4; ~`7.988 MiB` livres antes dos daemons)

### 2.1 Memória RAM

| Componente | Consumo Estimado | Observação |
|---|---:|---|
| `faster-whisper` (`small`, `int8`, daemon residente) | ~1.500 MB (1,5 GB) | Fica carregado para responder em < 1,5s |
| `piper-tts` (`jarvis-high.onnx` pré-aquecido) | ~150–250 MB | Residente para áudio em ~150–200ms |
| `PEARL_HUD` (`pretty-events` otimizado, só quando aberto) | ~80–150 MB | 0 MB quando a janela está fechada |
| Tailscale + Syncthing + Hyprland | ~100–200 MB | Uso leve em background |
| **Total adicionado pela Superestrutura** | **~1,85 a 2,10 GB** | |
| **RAM que sobra para o sistema e apps (ex: browser, IDE)** | **~5,9 GB livres** | Folgado para uso diário |

### 2.2 Armazenamento Adicional no `RTBS_APEX`

| Item | Espaço Consumido |
|---|---:|
| `faster-whisper` (`small` int8) + venv dedicado | ~0,8 – 1,2 GB |
| `piper-tts` + `jarvis-high.onnx` + `.onnx.json` (já instalado) | ~0,2 – 0,3 GB |
| `PEARL_HUD` (`pretty-events` build estático) | ~5 MB |
| Vault Obsidian (`~/JARVIS-Vault`) | ~0,1 – 0,5 GB |
| **Total ocupado pelos módulos da Superestrutura** | **~1,2 – 2,0 GB** |

---

## 3. Resumo Executivo de Gargalos
- **Gargalo de RAM eliminado:** Com os **8 GB DDR3** do `i5-4460`, o servidor opera com ~5 GB de folga mesmo com LLM residente.
- **Único ponto de atenção físico:** Saúde do HD mecânico de 256 GB (validar com `smartctl -H`) e ausência de bateria no desktop (manter `ext4` seguro + `SQLite WAL` + espelho no Syncthing; papel do notebook Celeron antigo ainda em definição).
