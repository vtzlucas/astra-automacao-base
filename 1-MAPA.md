# 1. Mapa: o que existe

Conferido em 21/12/2026. «No ar» = rodando no servidor `srv1810465` (ver `4-HOSPEDAGEM.md`).

| # | Sistema | Para quê | Estado | Onde roda | Código |
|---|---|---|---|---|---|
| 1 | **Bia** | Atendente de WhatsApp para clínica odontológica: conversa, marca, remarca e cancela, grava na agenda do Google | v24 no ar desde 20/12 02:54. **Só números de teste**; não atende paciente de verdade. v25 pronta, fora do servidor | Servidor: `clinica-nucleo-1`, `clinica-n8n-1`, `clinica-postgres-1` | `vtzlucas/astra-trabalho`, pasta `sistema-clinica` |
| 2 | **Lya** | Assistente de WhatsApp do Lucas (agenda, lembretes, ligação por voz, prospecção a frio SDR) | No ar | Servidor: serviço `claude-whatsapp` e `lya-ponte`, pasta `/home/claude/astra-assistente` | `vtzlucas/astra-assistente` |
| 3 | **Posts diários** | Pilha que gera posts do Instagram @vtz.lucas (n8n + renderizador) | No ar, isolada (fase 1) | Servidor: `astra-posts-n8n`, `astra-posts-render`, pasta `/opt/astra-posts` | `vtzlucas/astra-trabalho`, pasta `posts-diarios`; contrato em `base/contratos/POSTS-DIARIOS-VPS-FASE1.md` |
| 4 | **Pilha pIAzito (antiga)** | n8n, Evolution API, painel, Postgres e Redis do projeto pIAzito e da Odonto Demo. Convive no servidor; **não mexer daqui** | No ar há 8 semanas | Servidor: `piazito-*` | indefinido (ver `7-INDEFINIDO.md`) |
| 5 | **Astra OS** (ex-Lytic System) | CRM, agenda e atendente de IA no WhatsApp, do João | Repositório do João | Vercel + Supabase (conforme o próprio README) | `jaokzz/astra-app` |
| 6 | **Site da Astra Labs** | Site institucional (Next.js) em astralabs.agency | No ar | Vercel | `jaokzz/astra-website` |
| 7 | **Kit n8n local** | n8n de teste no Mac (porta 5690, só 127.0.0.1) para construir fluxo antes de publicar | Ferramenta de bancada | Mac do Lucas | `Astra Base`, `pacotes/automacao/kit/` |
| 8 | **Processo de vídeo** | Skills e moldes de vídeo com Claude Code | Repositório do João | – | `jaokzz/astra-processo-video` |

## Como a Bia funciona (resumo de 1 minuto)
1. O paciente manda mensagem no WhatsApp. A **Uazapi** (provedor de WhatsApp, instância própria) avisa o **núcleo** (`clinica-nucleo-1`).
2. O núcleo separa a clínica (cada clínica tem **um banco de dados próprio**, criado de um molde) e chama o **n8n** (`clinica-n8n-1`, 16 fluxos, 13 ativos).
3. O n8n usa o modelo **Claude Haiku 5.5** (reserva: gpt-4.1-mini) e a **agenda do Google** (conta de serviço) para conversar e marcar.
4. A resposta volta pelo núcleo e pela Uazapi ao paciente.
5. A equipe vê as conversas no painel do núcleo (login por convite; a Astra nunca conhece a senha).

Clínica de teste: **Odonto Aurora** (fictícia), com 2 agendas do Google.

Detalhe técnico e estado de cada defeito: `~/AstraTrabalho/sistema-clinica/docs/ESTADO.md`. Regras vigentes: `docs/DECISOES.md`. Desenho: `docs/mapa/index.html`.

## Como a Lya funciona (resumo)
- Roda como **Claude Code dentro de um tmux** no servidor (serviço `claude-whatsapp`), usando a instância `lia-lucas` da Uazapi (chip do Lucas, final 0717).
- Ligação por voz: serviço `lya-ponte` + agente da ElevenLabs.
- Tarefas agendadas do usuário `claude`: lembretes (a cada minuto), piloto (02:50) e backup restic (06:00).
- Modo teste da clínica: o Lucas manda `!bia` no WhatsApp e a Lya ignora as mensagens dele para a Bia responder no mesmo número; `!lya` volta. `!novo` apaga o contexto de teste da Bia.
- Persona (jeito de falar) é decisão do Lucas: arquivos em `persona/`.

## Estado de cada sistema em uma frase
- Bia: provada só em teste simulado e no WhatsApp do Lucas; 3.288 testes do núcleo passam; v24 ainda não foi usada por ninguém no WhatsApp real (20/12).
- Lya: no ar; foto de 08/12 nos repositórios `lya-astra-privado` e `assistente-ia-whatsapp`, a fonte da verdade é o servidor e `vtzlucas/astra-assistente`.
