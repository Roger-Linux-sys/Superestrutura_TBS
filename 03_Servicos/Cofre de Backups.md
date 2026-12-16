---
tipo: servico
modulo: Backup
hospedeiro: RTBS_RESTLESS_PULSE (i5-4460)
ferramentas:
  - Syncthing
  - BorgBackup / rsync
tags:
  - servico
  - backup
---

# Serviço: Cofre de Backups

Gestão de preservação dos dados da infraestrutura com repositório no [[RTBS_RESTLESS_PULSE]].

## Alvos de Backup
- **Dotfiles & Repositórios**: Espelhados do [[RTBS_APEX]].
- **Fotos & Documentos**: Sincronizados continuamente do [[PEARL_RELAY]].
- Registra o status de integridade no [[Dashboard]] e nos logs diários.
