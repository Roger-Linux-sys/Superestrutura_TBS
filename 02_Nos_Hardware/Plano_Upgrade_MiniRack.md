---
tipo: hardware-upgrade
sistema: "⨂ Superestrutura_TBS ⨂"
alvo: "[[RTBS_RESTLESS_PULSE]]"
data: 2026-11-30
tags:
  - homelab
  - mini-rack
  - hardware
  - orcamento
---

# ⨂ Plano de Upgrade — Mini-Rack & Servidor Dedicado

Lista de peças e estimativa de custo no Brasil para evoluir o [[RTBS_RESTLESS_PULSE]] de um notebook legado para um servidor compacto dedicado (baixo consumo e silencioso).

---

## 1. Lista de Peças

### Núcleo Computacional (PC Servidor)
- **Mini PC corporativo usado** (*Dell OptiPlex Micro*, *Lenovo ThinkCentre M710q/M720q* ou *HP ProDesk Mini*):
  - Especificação alvo: **Intel Core i5 (7ª ou 8ª geração)**, **8 GB ou 16 GB DDR4**, suporte a **AVX2**, baia **SATA 2,5"** (para reaproveitar o SSD Kingston A400 240 GB).
  - Consumo típico: ~10–25W em repouso.
  - **Preço estimado:** `R$ 650 a R$ 1.100` (usado).

### Rede e Elétrica (Essenciais)
- **Switch Gigabit 5 ou 8 portas** (ex.: TP-Link `TL-SG105` / `TL-SG108`): `R$ 90 a R$ 170`
- **Cabos de rede Cat6** (*patch cords* curtos de 0,5m–1m + cabo até o roteador): `R$ 40 a R$ 80`
- **Filtro de linha / proteção contra surtos** (iClamper Energia 5 ou régua de rack): `R$ 60 a R$ 130`
- **Nobreak / UPS 600VA** *(altamente recomendado para proteger SSD e SQLite contra quedas de luz)*: `R$ 300 a R$ 450`

### Estrutura e Estética (Opcionais)
- **Mini-Rack 10" (6U–8U):**
  - Impressão 3D / perfil de alumínio / chapa nacional: `R$ 250 a R$ 550`
  - Importado pronto (estilo *DeskPi RackMate*): `R$ 700 a R$ 1.100+`
- **Display LCD 7" HDMI** *(puramente estético, já que o servidor é headless via SSH)*: `R$ 200 a R$ 350`

---

## 2. Previsão de Orçamento Total

| Nível | O que inclui | Estimativa Total |
|---|---|---:|
| **1. Funcional "Raiz"** | Mini PC i5 usado + Switch Gigabit + Cabos Cat6 + iClamper | **R$ 840 a R$ 1.480** |
| **2. Mini-Rack Completo** | Tudo acima + Mini-Rack 10" (3D/nacional) + Nobreak 600VA | **R$ 1.390 a R$ 2.480** |
| **3. Mini-Rack "Vitrine"** | Tudo acima + Rack metálico importado + Telinha LCD 7" | **R$ 2.040 a R$ 3.380** | ---

> **Atualização (2026-12-16):** O servidor principal foi atualizado a **custo R$ 0** com a aquisição de um **Desktop Intel Core i5-4460 + 8 GB DDR3 dual-channel + HD 256 GB**. A lista abaixo permanece como referência caso no futuro você queira compactar o desktop para um Mini-Rack 10" com Nobreak.

## 3. Passo Intermediário Barato (Se Quiser Melhorar Antes de Um Mini-Rack)
- **Plano futuro — cabo de rede direto** do desktop `i5-4460` no roteador (hoje o servidor usará Wi-Fi nativo; Ethernet cabeada fica para o futuro) já resolve a rede sem precisar comprar switch se houver porta livre no roteador (ou switch Gigabit ~R$ 90 se faltarem portas).
- Seguir o [[Padrao_Portabilidade_Servidor]] desde o dia 1 para migrar tudo em menos de 30 minutos em qualquer troca futura.
