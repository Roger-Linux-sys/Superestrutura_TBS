---
tipo: hardware
no: RTBS_RESTLESS_PULSE
hardware: Desktop Intel Core i5-4460 (Haswell, 4C/4T, AVX2)
papel: Servidor Central 24/7
ram: 8GB DDR3
armazenamento: 256GB HD SATA
so: Debian 13 Server Headless
rede: Wi-Fi (Ethernet no futuro)
ip_local: pendente
status: migrando_para_i5_4460
tags:
  - hardware
  - servidor
---

# Nó: `RTBS_RESTLESS_PULSE` (Desktop i5-4460 — 24/7)

O núcleo de processamento contínuo da **⨂ Superestrutura_TBS ⨂**. Substitui o notebook Celeron legado como servidor principal com **custo R$ 0**, trazendo **AVX2**, **8 GB de RAM** e **rede Gigabit cabeada**.

## Capacidades Desbloqueadas (i5-4460 + 8 GB + HD 256 GB)
- **LLM + RAG residentes 24/7:** `Qwen3-4B-Instruct-2507` (`Q4_0` / `Q4_K_M`, sem `<think>`, `-c 8192`, KV `q8_0`) carregado continuamente na RAM DDR3 dual-channel (~3,7 GiB com cache), ainda deixando **~3,5–4 GB livres**. Usar `--slot-save-path` + whitelist local antes do LLM.
- **STT Remoto Flexível:** `Vosk` (`vosk-model-small-pt-0.3`) para resposta instantânea, com opção de `faster-whisper` (`tiny`/`base` `int8`) graças ao AVX2.
- **Sistema Operacional Headless:** Debian 13 sem interface gráfica (ainda não instalado); toda arte visual (`PEARL_HUD`) roda no [[RTBS_APEX]].
- **Disco (256 GB HD):** Validar integridade física com `smartctl -H` no disco raiz detectado com `lsblk` antes de colocar em 24/7. O boot inicial é mais lento que SSD, mas irrelevante para operação 24/7 com modelos já em RAM.

## Responsabilidades
- Hospedar a API local do JARVIS (FastAPI / porta `8080`, protegido por `X-JARVIS-Key` e Pydantic).
- Processar comandos remotos de áudio do [[PEARL_RELAY]] ([[Voz & STT]]).
- Executar o daemon [[Guardião de Rede]] + SQLite `WAL` + `GET /events/stream` para o `PEARL_HUD`.
- Servir como hub central do [[Cofre de Backups]] via Syncthing.

## Notebook Legado (Positivo Celeron 2 GB) — *Papel em Definição*
- O usuário ainda está decidindo o destino final do notebook antigo. Opções mapeadas:
  - **Backup frio / espelho** (redundância física caso o HD de 256 GB falhe).
  - **Ambiente de testes (*staging*)** antes de aplicar mudanças no servidor principal.
  - **Watchdog / economia noturna**.

## Links Relacionados
- Conecta-se a: [[RTBS_APEX]], [[PEARL_RELAY]]
- Alimenta: `05_Logs/`
