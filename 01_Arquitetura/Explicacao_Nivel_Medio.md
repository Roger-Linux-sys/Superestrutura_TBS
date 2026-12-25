---
tipo: explicacao-tecnica
sistema: "⨂ Superestrutura_TBS ⨂"
publico: nivel-medio
data: 2026-12-16
tags:
  - arquitetura
  - nivel-medio
  - documentacao
---

# ⨂ Superestrutura_TBS ⨂ — Visão Técnica (Nível Médio)

Documento pensado para quem já conhece noções de Linux, redes locais, APIs e hardware, mas não precisa dos detalhes de baixo nível de CPU ou compilação.

---

## 1. Arquitetura Distribuída (Quem faz o quê)

| Nó | Hardware / Sistema | Papel na Rede |
|---|---|---|
| [[RTBS_APEX]] | IdeaPad 1 (i3-1215U, 12 GB RAM) — Arch Linux + Hyprland 0.57 (Lua) | Captura de áudio local (`faster-whisper`), síntese de voz (`Piper` + `pw-play`), controle de janelas (`hyprctl`) e painel visual (`PEARL_HUD`). |
| [[RTBS_RESTLESS_PULSE]] | Desktop (i5-4460, 8 GB DDR3, HD 256 GB) — Debian 13 Headless | Servidor central 24/7 em Wi-Fi (Ethernet no futuro): API `FastAPI`, `Vosk` (áudio do celular), LLM `Qwen3-4B-Instruct-2507`, RAG (`sqlite-vec`), `SQLite` de telemetria e hub `Syncthing`. |
| [[PEARL_RELAY]] | Android (Termux + Syncthing) | Satélite móvel para comandos remotos fora de casa e sincronização de notas/fotos. |
| `PEARL_ARRAY` | Vault Obsidian (`~/JARVIS-Vault`) | Base de conhecimento, tarefas diárias e documentação sincronizada entre os 3 nós. | *(O notebook Celeron 2 GB antigo está com papel em definição — provável espelho de backup ou ambiente de testes).*

---

## 2. Fluxo de Voz e Decisão (Rápido vs. Inteligente)
1. **Transcrição Offline (STT):**
   - No PC principal (`RTBS_APEX`), o `faster-whisper` (`small`, `int8`) fica carregado na memória como serviço para responder em **< 1,5s**.
   - Pelo celular (`PEARL_RELAY`), o áudio vai para o servidor (`Vosk`) para transcrição leve e rápida.
2. **Roteamento em Duas Camadas:**
   - **Camada 1 — Whitelist local (`< 5 ms`):** ~30%–85% dos comandos curtos (*"abre o terminal"*) batem direto na lista conhecida e executam sem acordar o LLM.
   - **Camada 2 — `Qwen3-4B-Instruct-2507` + RAG:** pedidos com múltiplas etapas, dúvidas técnicas ou buscas no Obsidian vão para o modelo `4B` (sem modo *thinking* para não travar a resposta), que consulta o índice vetorial local (`sqlite-vec`).
3. **Validação e Resposta (TTS):**
   - Toda ação gerada passa por validação **Pydantic** + catálogo de 3 níveis (`free`, `voice_confirm`, `blocked`) antes de tocar no Linux.
   - A resposta volta em inglês para o `Piper` (`glados-high.onnx`), que toca no `PipeWire` frase a frase.

---

## 3. Rede, Observabilidade e Segurança
- **Acesso remoto + Modo Offline:** **Tailscale** conecta o celular na escola ao servidor sem abrir portas no roteador; se a internet cair, os scripts fazem fallback automático para o **IP fixo da LAN / `.local`**.
- **Sync sem conflitos:** **Syncthing** com `.stignore` ignorando estados temporários do Obsidian e lixeira de versões (30 dias).
- **Segurança:** API FastAPI protegida por chave por dispositivo (`devices.yaml` + `X-JARVIS-Key`), rate limit (`SlowAPI`), nenhum daemon rodando como `root` e SSH restrito (`command=`) para o servidor só poder disparar ações autorizadas no `RTBS_APEX`.
- **Visual (`PEARL_HUD`):** Interface Canvas 2D adaptada do `MoulikRT/pretty-events` rodando **apenas no `RTBS_APEX`**, alimentada por eventos reais do servidor via `GET /events/stream`.
