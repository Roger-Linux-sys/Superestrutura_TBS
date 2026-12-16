---
tipo: apresentacao
sistema: "⨂ Superestrutura_TBS ⨂"
publico: leigos
data: 2026-12-16
tags:
  - apresentacao
  - visao-geral
---

# ⨂ Superestrutura_TBS ⨂ — Explicação Simples (Para Leigos)

## O que é este projeto em uma frase?
É um **assistente pessoal por voz (inspirado no JARVIS)** que roda **100% dentro dos meus próprios aparelhos**, sem depender de nuvem comercial e sem enviar áudio, fotos ou anotações para empresas como Google, Amazon ou OpenAI.

---

## Por que não usar Alexa, Siri ou ChatGPT?
- **Privacidade total:** Tudo o que eu falo, anoto ou fotografo fica guardado apenas nos meus dispositivos.
- **Custo zero de assinatura:** Não pago mensalidade de nuvem para guardar arquivos nem para usar inteligência artificial.
- **Funciona mesmo sem internet:** Se a internet de casa cair, os aparelhos continuam conversando entre si pela rede local.

---

## Como os aparelhos trabalham em equipe?
Em vez de comprar equipamentos caros, o projeto reaproveita o hardware que eu já tenho em casa, dividindo cada tarefa pelo ponto forte de cada máquina:

1. **O Notebook Principal (`RTBS_APEX` — meu computador de uso diário)**
   - **O que ele faz:** É quem me escuta quando estou na mesa, transforma minha fala em texto em menos de 1,5 segundo, fala as respostas com a voz em inglês do JARVIS e exibe o painel visual animado (`PEARL_HUD`) mostrando o sistema vivo.

2. **O Computador Servidor 24h (`RTBS_RESTLESS_PULSE` — desktop i5-4460)**
   - **O que ele faz:** Fica ligado no cabo de rede o dia inteiro sem monitor. Ele guarda minhas anotações e fotos, recebe comandos enviados pelo celular quando estou fora (como na escola), monitora se a internet de casa está funcionando e roda a inteligência artificial local (`Qwen3-4B`) para entender pedidos mais complexos.

3. **O Celular (`PEARL_RELAY` — o controle remoto de bolso)**
   - **O que ele faz:** Permite gravar um comando de voz ou anotar uma ideia na rua/escola e enviar direto para o meu servidor em casa por um túnel criptografado.

4. **O Caderno Digital (`PEARL_ARRAY` — Obsidian)**
   - **O que ele faz:** É onde todas as tarefas, notas e registros do sistema ficam organizados e sincronizados automaticamente entre o PC, o servidor e o celular.

*(Nota: um notebook antigo Celeron também faz parte do inventário do projeto, com o papel ainda em definição — como possível cópia de backup ou bancada de testes).*

---

## O que o sistema faz na prática no dia a dia?
- **Comandos instantâneos no computador:** Pedidos diretos (*"abre o terminal"*, *"checa a rede"*) são reconhecidos na hora por uma lista rápida, sem precisar esperar a IA pensar.
- **Pedidos com várias etapas:** Se eu pedir algo mais complexo ou que misture várias ações e consultas às minhas notas, a inteligência artificial local (`4B`) interpreta tudo e responde.
- **Resumo matinal falado:** Todo dia de manhã, o sistema lê minhas tarefas anotadas e fala um resumo em voz alta.
- **Segurança contra erros:** A IA **não tem liberdade total** no computador. Tudo passa por uma checagem rígida e fica dividido em 3 níveis:
  - **Livre:** ações simples (abrir programas, ler notas).
  - **Confirmação por voz:** ações sensíveis (como fechar janelas) só acontecem se eu confirmar falando *"sim"*.
  - **Bloqueado:** ações perigosas (como desligar o servidor ou apagar arquivos) nunca podem ser feitas por voz.
