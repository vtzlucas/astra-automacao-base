# 4. Hospedagem: o que roda onde

Conferido em 21/12/2026, por leitura no servidor (nada foi mudado).

## O servidor
| Item | Valor |
|---|---|
| Provedor | Hostinger, **conta do Lucas** (VPS KVM 2) |
| Nome | `srv1810465` |
| Endereço | `179.197.225.64` |
| Tamanho | 8 GB de memória, 2 CPUs, disco de 96 GB (28 GB usados, 29%) |
| Entrar | `ssh -i ~/.ssh/hostinger_vps root@179.197.225.64` (chave só no Mac do Lucas; ver `3-CHAVES.md`) |
| Portas abertas ao mundo | 22 (SSH), 80 e 443 (Caddy). A 8788 só aceita a rede interna do Docker (`172.18.0.0/16`, regra «assistente») |
| Firewall | `ufw` ativo |

## Endereços públicos (todos pelo Caddy, com HTTPS automático)
| Endereço | Vai para | O que é |
|---|---|---|
| `https://clinica.179-197-225-64.sslip.io` | contêiner `clinica-nucleo`, porta 8710 | Núcleo e painel da Bia |
| `https://clinica-n8n.179-197-225-64.sslip.io` | contêiner `clinica-n8n`, porta 5678 | Editor do n8n da Bia |
| `https://assistente.179-197-225-64.sslip.io` | `172.18.0.1:8788` | Entrada da Lya |
| 3 endereços definidos por variável (`N8N_HOST`, `EVOLUTION_HOST`, `PANEL_HOST` do Caddy do pIAzito) | n8n, Evolution API e painel do pIAzito | Pilha antiga; os nomes ficam no ambiente do Caddy, não anotados aqui |

`sslip.io` é um serviço público que transforma o IP no nome: não é domínio da Astra. Passar para `astralabs.agency` é decisão em aberto.

## Contêineres (Docker)
| Nome | Imagem | Projeto | Para quê |
|---|---|---|---|
| `clinica-nucleo-1` | `clinica-nucleo` (marcas `v24`, `latest` …) | Bia | Núcleo: recebe o WhatsApp, separa clínicas, painel |
| `clinica-n8n-1` | `n8nio/n8n:3.5.5` | Bia | 16 fluxos (13 ativos; 17, 19 e 20 desligados) |
| `clinica-postgres-1` | `postgres:18.7-alpine` | Bia | Bancos `controle`, `clinica_molde`, `clinica_aurora` e o do n8n |
| `astra-posts-n8n` | `n8nio/n8n:3.5.5` | Posts | n8n dos posts (1 GB, porta só em `127.0.0.1:5690`) |
| `astra-posts-render` | `astra-posts-render` | Posts | Renderizador de imagem/vídeo (2 GB, 1 CPU) |
| `piazito-caddy-1` | `caddy:2-alpine` | pIAzito | **Proxy de todos os endereços acima** |
| `piazito-evolution-api-1` | `evoapicloud/evolution-api:v2.3.7` | pIAzito | Evolution API (WhatsApp antigo, Odonto Demo) |
| `piazito-painel-1` | `node:20-alpine` | pIAzito | Painel do pIAzito |
| `piazito-postgres-1` | `postgres:16-alpine` | pIAzito | Banco do pIAzito |
| `piazito-redis-1` | `redis:7-alpine` | pIAzito | Cache/buffer |

**O Caddy é do projeto pIAzito e serve a Bia e a Lya também.** Se ele cair, tudo fica sem endereço. Não reinicie sem avisar.

## Serviços fora do Docker (systemd)
| Serviço | Para quê |
|---|---|
| `claude-whatsapp.service` | A Lya: Claude Code dentro de um tmux, usuário `claude` |
| `lya-ponte.service` | Ponte da ligação de voz da Lya |

## Tarefas agendadas
| Quem | Quando | O que faz |
|---|---|---|
| `root` | 02:50 todo dia | `/opt/astra-posts/segredos/extrair-destino.sh`: extrai o destino da Lya (1 linha) para os posts |
| `claude` | a cada minuto | `rotinas/lembrete.py tick` (lembretes da Lya) |
| `claude` | 02:50 | `rotinas/piloto.py` |
| `claude` | 06:00 | `ops/backup.sh` (backup restic da Lya) |

Todas as tarefas do `claude` rodam em `/home/claude/astra-assistente` com `TZ=America/Sao_Paulo`.

## Pastas (`/opt` e `/home/claude`)
| Pasta | Tamanho | Conteúdo |
|---|---|---|
| `/opt/clinica` | 17 MB | Obra da Bia no servidor: `compose*.yml`, `producao.env`, `nucleo`, `fluxos`, `operar`, `painel`, `preparo`, guias |
| `/opt/clinica-backups` | 48 MB | Cópia do banco antes de cada troca de versão: `antes-v20-20261219`, `antes-v21-20261219-1913`, `antes-v22-20261219-1933`, `antes-v23-20261219-2341`, `antes-v24-20261220-0554`, `antes-noite-20261217-0538` |
| `/opt/clinica-preparo-v20` | 5 MB | Conteúdo não conferido (nome sugere o preparo da v20) |
| `/opt/astra-posts` | 2,1 GB | Pilha dos posts diários (`LEIA.md` dentro) |
| `/opt/lya-ponte` | 340 MB | Programa da ligação (`current`, `releases`, `atualizar-ponte.sh`) |
| `/opt/lya-ponte-spike` | 141 MB | Conteúdo não conferido (nome sugere teste da ponte) |
| `/opt/opensquad-1` | 577 MB | Conteúdo não conferido (projeto OpenSquad, antigo) |
| `/opt/backups` | 502 MB | Conteúdo não conferido |
| `/opt/piazito`, `/opt/painel-data` | 128 KB e 492 KB | Pilha pIAzito |
| `/home/claude/astra-assistente` | – | Código e `.env` da Lya (fonte da verdade junto com o repositório) |
| `/home/claude/backup-restic` | – | Repositório de backup restic da Lya |

## Outras hospedagens (fora do servidor)
| O quê | Onde | Observação |
|---|---|---|
| Site da Astra Labs (`astralabs.agency`) | Vercel; DNS na Cloudflare; e-mail na Hostinger | Código em `jaokzz/astra-website`; titular das contas: indefinido |
| Astra OS | Vercel + Supabase | Conforme o README de `jaokzz/astra-app`; titular: João (a confirmar) |
| Sites de clientes (ex.: Piazito Recreações, publicado na Vercel em 18/12) | Vercel | Titular da conta Vercel: indefinido. Ao conferir um site no ar, **não varra por `curl`**: aciona a tela de verificação (403). Use o navegador |
| Mídia pesada da obra | Release do GitHub em `vtzlucas/astra-trabalho` (`_midia-release-20261220`) | Descrição do repositório: texto no git, mídia em release |

## Backups: o que existe e o que falta
- **Existe:** banco da Bia copiado antes de cada troca de versão (`/opt/clinica-backups`); backup restic da Lya às 06:00; cópias dos fluxos do n8n em `.local/backups-producao/` da obra.
- **Falta:** cópia do `.env` da Lya e da senha do restic fora do servidor; backup automático diário do banco da Bia (hoje só antes de trocar de versão); cópia da chave SSH. Ver `7-INDEFINIDO.md`.

## Limite de recursos
Em 07/12 o servidor tinha 7.940 MB de memória e ~6.300 MB livres, sem swap. Naquele dia o n8n do pIAzito usava 501 MiB, a Evolution 316 e o Postgres do pIAzito 315; o n8n dos posts tem teto de 1 GB e o renderizador de 2 GB. Antes de subir algo novo, meça (`free -m`, `docker stats --no-stream`).
