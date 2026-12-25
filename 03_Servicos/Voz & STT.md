---
tipo: servico
modulo: STT
engine: faster-whisper (RTBS_APEX) + Vosk (RTBS_RESTLESS_PULSE)
soberania: processamento 100% local
tags:
  - servico
  - voz
---

# Serviço: Voz & STT (Speech-to-Text)

Arquitetura híbrida com processamento 100% local para garantir **soberania digital** e **baixa latência (< 1.5s)** respeitando o limite físico de cada nó. *(Nota: o acesso remoto via Tailscale depende do serviço de coordenação deles.)*

## Divisão de Motores
1. **[[RTBS_APEX]] (IdeaPad / i3-1215U) → `faster-whisper` (Daemon Residente)**:
   - Roda localmente em memória (`compute_type="int8"`, `beam_size=1`) com corte prévio de silêncio via `sox`.
   - Mantém alta precisão em português + termos técnicos em inglês (*Hyprland*, *Git*, *Obsidian*).
   - Envia apenas o **texto transcrito** para a API do [[RTBS_RESTLESS_PULSE]] (ou executa localmente se offline/fora de casa).
2. **[[RTBS_RESTLESS_PULSE]] (Desktop i5-4460 / 8GB RAM / AVX2) → `Vosk` (`vosk-model-small-pt-0.3`) ou `faster-whisper` (`tiny`/`base` `int8`)**:
   - Motor dedicado a comandos de voz remotos vindos do [[PEARL_RELAY]] (Smartphone).
   - `Vosk` garante resposta instantânea (< 0.5s); com AVX2 e 8 GB no i5-4460, `faster-whisper` leve também é viável se precisar de maior precisão em PT-BR.

## Notas de Latência e Decisões
- **2026-11-27**: Testes iniciais com Whisper sem modo daemon/otimização resultaram em **10s+ de espera**.
  - *Resolução*: Separação entre `faster-whisper` residente no [[RTBS_APEX]] e `Vosk` leve no [[RTBS_RESTLESS_PULSE]].
  - Relacionado: [[Log Diário - 2026-11-27]]
