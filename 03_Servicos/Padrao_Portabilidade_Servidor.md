---
tipo: arquitetura
sistema: "⨂ Superestrutura_TBS ⨂"
alvo: "[[RTBS_RESTLESS_PULSE]]"
data: 2026-11-30
tags:
  - portabilidade
  - deploy
  - servidor
---

# ⨂ Padrão de Portabilidade e Migração — `RTBS_RESTLESS_PULSE`

Diretriz obrigatória para garantir que tudo o que for desenvolvido hoje no [[RTBS_RESTLESS_PULSE]] (Desktop i5-4460 8 GB) possa ser transferido para outro hardware (ou testado no notebook Celeron legado) sem reescrever código nem perder dados.

---

## 1. Separação Estrita de Diretórios

| Caminho | O que fica aqui | Vai no Git? | Vai no Backup/Migração? |
|---|---|---|---|
| `/opt/superestrutura/` | Código Python, `requirements.txt`, scripts, templates `systemd` | ✅ Sim | Não (vem do `git clone`) |
| `/etc/superestrutura/env` | Variáveis locais (IP LAN, portas, API keys, caminhos) | ❌ Nunca | ✅ Sim |
| `/var/lib/superestrutura/` | Banco SQLite (`WAL`), índice `sqlite-vec`, modelos (`vosk`, `.gguf`), pasta Syncthing | ❌ Não | ✅ Sim (dados vivos) |

> **Regra de código:** Nenhum script pode ter IP, caminho absoluto de usuário (`/home/...`) ou chave hardcoded. Tudo lê `/etc/superestrutura/env`.

---

## 2. Por que não usar Docker agora?
- Em máquinas muito restritas (como o notebook Celeron 2 GB legado), containers adicionam ~100–200 MB de overhead; no Desktop i5-4460 (8 GB) já cabe, mas manter **Debian + `venv` + `systemd`** continua mais simples, rápido e padronizado entre ambos.
- Rodar direto em **Debian + `venv` + `systemd`** entrega a mesma portabilidade via script de instalação, com consumo mínimo de memória.
- Se no futuro o servidor tiver 8–16 GB de RAM, empacotar em `docker-compose` / `podman` será trivial porque código, config e dados já estarão isolados.

---

## 3. Setup Idempotente (`install.sh`) e Detecção de CPU
O script de provisionamento deve:
1. Instalar pacotes base (`python3-venv`, `zram-tools`, `avahi-daemon`, `sqlite3`, `tailscale`, `syncthing`).
2. Criar o usuário dedicado sem privilégios (`jarvis`) — nunca rodar a API como `root`.
3. **Detectar `avx2` automaticamente em `/proc/cpuinfo`:**
   - **Sem `avx2` (Celeron atual):** compila `llama.cpp` com `-DGGML_NATIVE=OFF -DGGML_AVX2=OFF -DGGML_AVX=OFF -DGGML_FMA=OFF`.
   - **Com `avx2` (PC novo):** compila com otimizações nativas ligadas, acelerando o LLM de 3x a 5x sem alterar o código Python.
4. Instalar e habilitar os units do `systemd` (`MemoryMax`, `OOMScoreAdjust`, timer de limpeza do SQLite).

---

## 4. Checklist de Migração para Máquina Nova
1. **Opção A (física):** Como o HD de 256 GB é SATA padrão, é possível migrar o disco direto para outra máquina com baia SATA (se compatível).
2. **Opção B (limpa via rede):**
   - Subir Debian headless no servidor novo e rodar `git clone` + `install.sh`.
   - Copiar `/etc/superestrutura/` e `/var/lib/superestrutura/` do servidor antigo via `rsync -avz`.
   - Transferir o hostname `rtbs-restless-pulse` (Tailscale + Avahi) e a reserva de IP fixo no roteador para o MAC novo.
   - Resultado: [[RTBS_APEX]] e [[PEARL_RELAY]] continuam funcionando sem precisar alterar nada nos clientes.
