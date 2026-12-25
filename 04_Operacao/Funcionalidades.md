---
tipo: catalogo
sistema: "⨂ Superestrutura_TBS ⨂"
status: consolidado
tags:
  - catalogo
  - funcionalidades
  - recursos
---

# ⨂ JARVIS: Catálogo Completo de Funcionalidades

Compêndio dos recursos do ecossistema distribuído (**`RTBS_APEX`** + **`RTBS_RESTLESS_PULSE`** + **`PEARL_RELAY`** + **`PEARL_ARRAY`**), separados por estado real de implementação.

---

## Resumo de Estado

* **Funciona hoje**:
  * Síntese de voz local via **Piper TTS** (`glados-high.onnx`, `en_US`, `22050 Hz`).
  * Gravação de áudio por `Super + J` / `Super + Shift + J` no Hyprland com resposta fixa.
  * Vault Obsidian (`PEARL_ARRAY`).
  * Vídeo de apresentação (`assets/superestrutura_tbs_launch.mp4`).
* **Pronto no kit, não testado**:
  * Kit de deploy v0 (`~/superestrutura-deploy`, fora do repo): API `FastAPI` mínima (`/healthz` público; `/intent` stub com `device_id`), `env.example`, `install.sh`, units `systemd` e scripts (`wal-prune.sh`, `wifi-nosleep.sh`).
* **Planejado**:
  * Instalação do Debian 13 no desktop `i5-4460` (`RTBS_RESTLESS_PULSE`), STT (`faster-whisper` / `Vosk`), LLM `Qwen3-4B-Instruct-2507 Q4_0` + RAG (`sqlite-vec`), controle do desktop por voz, briefing matinal, Guardião de Rede, Syncthing, integração mobile (`PEARL_RELAY`), `PEARL_HUD` e geração automática de logs diários.

---

## 1. Interface de Voz & Audição (JARVIS Persona)

* **Voz Sintética Local** *(funciona hoje)*: Síntese local via **Piper TTS** usando voz sintética comunitária (`glados-high.onnx`).
* **Push-to-Talk com Toggle** *(funciona hoje com resposta fixa)*:
  * `Super + J` &rarr; Toca bipe suave de início (`blip_on.wav`) e abre o microfone em 16kHz mono nativo pelo PipeWire.
  * `Super + Shift + J` &rarr; Toca bipe de corte (`blip_off.wav`), encerra a gravação e retorna resposta fixa (integração com STT/LLM ainda planejada).
* **Comunicação Multilíngue Natural** *(planejado)*: O usuário fala em português brasileiro nativo e o JARVIS interpreta e responde em inglês formal e elegante estilo britânico.
* **Escuta Concorrente Segura (Anti-Eco / Mutex)** *(planejado)*: Trava de processo único (`/tmp/jarvis_say.lock`) para impedir falas atropeladas, loops de gravação ou vozes duplicadas.
* **Briefing Matinal Dinâmico** *(planejado)*: Ao logar no Hyprland, o JARVIS avalia o horário e saúda o usuário (*"Good morning, sir"*, *"Good afternoon, sir"* ou *"Good evening, sir"*), relatando o estado de integridade do ecossistema.
* **Janela de Resposta Pós-Briefing** *(planejado)*: Logo após o bom dia, o sistema abre automaticamente a escuta por voz com feedback sonoro para receber instruções imediatas sem precisar de atalhos.

---

## 2. Controle do Desktop & Execução de Tarefas (IdeaPad) *(planejado)*

* **Manipulação de Workspaces e Janelas**: Mudar de espaço de trabalho, organizar janelas ou abrir aplicativos específicos no Hyprland através de comandos falados.
* **Trava de Estação Sob Comando**: Execução instantânea do `hyprlock` por voz para proteger a máquina ao se afastar da escrivaninha.
* **Catálogo de Ferramentas com Permissões Estritas**:
  * *Comandos Livres*: Consultas de telemetria, troca de workspaces, controles de volume/brilho e status de apps.
  * *Comandos Críticos*: Reinicialização de nós ou encerramento de serviços exigem confirmação explícita por voz (*"Sir, do you confirm rebooting the server?"*).
  * *Comandos Destrutivos*: Bloqueados por padrão para evitar acidentes com erros de transcrição.
* **Integração Visual com Waybar & Dunst**: Notificações e indicadores de estado que mostram quando o assistente está ouvindo, processando ou respondendo.

---

## 3. Nó Sentinela & Servidor 24/7 (`RTBS_RESTLESS_PULSE` — Desktop i5-4460) *(pronto no kit v0, não testado / restante planejado)*

* **Operação Headless Dedicada** *(planejado — ainda não instalado)*: Sistema Debian 13 sem interface gráfica em Wi-Fi (Ethernet no futuro), com **8 GB DDR3 dual-channel** e **HD 256 GB**.
* **STT Remoto (`Vosk`) & LLM (`Qwen3-4B-Instruct-2507 Q4_0`)** *(planejado)*: Processa comandos de voz vindos do celular e pedidos multi-etapa via `llama.cpp` + RAG (`sqlite-vec`), protegidos por **whitelist local** e validação **Pydantic**.
* **Failover / Contingência Local** *(planejado)*: Se o servidor estiver fora da rede ou o `RTBS_APEX` estiver viajando, cada nó mantém operação independente sem interromper o serviço.
* **API Central em Rede Local + Tailscale** *(pronto no kit v0 como stub, não testado)*: Servidor HTTP (FastAPI) na porta `8080` com `/healthz` público e `/intent` em stub (`device_id`). *(Nota: o acesso remoto via Tailscale depende do serviço de coordenação deles.)*

---

## 4. Guardião de Conexão & Resiliência de Rede *(planejado)*

* **Healthcheck Contínuo de Internet**: Loop assíncrono de ping contra servidores DNS globais (1.1.1.1 / 8.8.8.8) a cada 15 segundos.
* **Auditoria de Quedas e Oscilações**: Registro automático de micro-quedas, tempo fora do ar e histórico de latência da operadora em um banco SQLite local.
* **Alerta Preventivo de Falha de Fibra**: Notificação instantânea na tela do IdeaPad se a conexão externa cair, evitando que o usuário fique tentando carregar páginas sem internet.
* **Histórico para o Briefing**: Se a internet oscilar de madrugada, o JARVIS inclui a informação no relatório matinal.

---

## 5. Cofre de Backups & Preservação de Dados *(planejado)*

* **Sincronização Contínua Celular &rarr; Servidor**: Toda vez que o celular conecta na rede, fotos e documentos são transferidos silenciosamente para o HD de 256 GB do [[RTBS_RESTLESS_PULSE]] via **Syncthing**.
* **Espelhamento Diferencial do PC**: Rotinas de snapshot comprimido dos repositórios de código (`dotfiles`, projetos de desenvolvimento e notas) para o disco do servidor.
* **Processamento 100% Local**: Nenhum arquivo, foto pessoal ou histórico de comando é processado em nuvens de terceiros; os dados permanecem nos seus nós. *(Nota: quando usado fora da LAN, o Tailscale depende do serviço de coordenação deles para estabelecer o túnel.)*

---

## 6. Integração Mobile (Smartphone Satélite) *(planejado)*

* **Controle Remoto Portátil via Termux**: Envio de comandos de voz à distância a partir de um atalho/widget na tela do celular.
* **Recepção de Notificações de Infraestrutura**: Avisos se backups foram concluídos ou se houver alertas de temperatura/falhas no servidor.

---

## 7. Painel Visual & Grafo de Conhecimento (Obsidian) *(vault funciona hoje; geração automática e Dataview planejados)*

* **Graph View Dinâmica**: Visualização em teia interativa conectando nós de hardware, serviços ativos, ferramentas e relatórios diários com cores semânticas.
* **Geração Automática de Logs Diários**: O [[RTBS_RESTLESS_PULSE]] gera arquivos Markdown diários (`05_Logs/Log Diário - YYYY-MM-DD.md`) com tabelas de estabilidade de rede, tarefas executadas e integridade de backups.
* **Dashboard Unificado**: Página central com consultas via plugin Dataview mostrando a saúde da infraestrutura nos últimos 7 dias.
